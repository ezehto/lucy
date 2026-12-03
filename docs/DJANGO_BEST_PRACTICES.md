# Django Code Best Practices & Guidelines

> Production-ready patterns for Django 5.x + Django REST Framework. Opinionated, practical, battle-tested.

---

## Table of Contents

1. [Models Best Practices](#models-best-practices)
2. [Query Optimization](#query-optimization)
3. [Views & Business Logic](#views--business-logic)
4. [Serializers](#serializers)
5. [Error Handling](#error-handling)
6. [Security](#security)
7. [Testing](#testing)
8. [Performance](#performance)
9. [Migrations](#migrations)
10. [Transactions](#transactions)
11. [Celery Deep Dive](#celery-deep-dive)
12. [Signals](#signals)
13. [API Versioning](#api-versioning)
14. [Logging & Observability](#logging--observability)
15. [Soft Deletes](#soft-deletes)
16. [Settings & Secrets](#settings--secrets)
17. [Senior Engineer Rule of Thumb](#senior-engineer-rule-of-thumb)

---

## Models Best Practices

### Keep Models Thin

Models should be **data containers with minimal behavior**. They define structure, constraints, and simple derived properties—not business logic.

```python
# GOOD: Thin model with properties and simple methods
class Order(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE, related_name="orders")
    status = models.CharField(max_length=20, choices=OrderStatus.choices)
    total_cents = models.PositiveIntegerField()
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["-created_at"]
        indexes = [
            models.Index(fields=["user", "status"]),
            models.Index(fields=["created_at"]),
        ]

    @property
    def total_dollars(self) -> Decimal:
        """Simple derived value - belongs in model."""
        return Decimal(self.total_cents) / 100

    @property
    def is_cancelable(self) -> bool:
        """Simple state check - belongs in model."""
        return self.status in [OrderStatus.PENDING, OrderStatus.CONFIRMED]

    def __str__(self) -> str:
        return f"Order {self.id} - {self.user.email}"


# BAD: Fat model with business logic
class Order(models.Model):
    # ... fields ...

    def cancel(self):
        """DON'T: This triggers side effects, sends emails, updates inventory."""
        if not self.is_cancelable:
            raise ValidationError("Cannot cancel")
        self.status = OrderStatus.CANCELED
        self.save()
        self.refund_payment()  # Side effect!
        self.send_cancellation_email()  # Side effect!
        self.restore_inventory()  # Side effect!
```

**Rule**: If a method has side effects beyond `self`, it belongs in a service.

### Model Methods vs Services

| Put in Model | Put in Service |
|--------------|----------------|
| Properties derived from own fields | Multi-model operations |
| Simple state checks (`is_active`, `is_expired`) | External API calls |
| String representations | Email/notification sending |
| Field validation (`clean()`) | Payment processing |
| Manager methods for common queries | Complex business rules |

### Relationships and `related_name`

Always define explicit `related_name` for clarity and IDE support:

```python
class User(AbstractUser):
    pass


class Organization(models.Model):
    owner = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name="owned_organizations",  # user.owned_organizations.all()
    )
    members = models.ManyToManyField(
        User,
        through="Membership",
        related_name="organizations",  # user.organizations.all()
    )


class Project(models.Model):
    organization = models.ForeignKey(
        Organization,
        on_delete=models.CASCADE,
        related_name="projects",  # org.projects.all()
    )
    lead = models.ForeignKey(
        User,
        on_delete=models.SET_NULL,
        null=True,
        related_name="led_projects",  # user.led_projects.all()
    )
```

**Convention**: Use plural nouns that describe the relationship from the related model's perspective.

### Indexing Strategy

```python
class Message(models.Model):
    sender = models.ForeignKey(User, on_delete=models.CASCADE, related_name="sent_messages")
    recipient = models.ForeignKey(User, on_delete=models.CASCADE, related_name="received_messages")
    content = models.TextField()
    is_read = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        indexes = [
            # Index fields you filter/order by frequently
            models.Index(fields=["recipient", "-created_at"]),  # Inbox query
            models.Index(fields=["sender", "-created_at"]),  # Sent query
            models.Index(fields=["recipient", "is_read"]),  # Unread count
        ]
        # Composite unique constraints also create indexes
        constraints = [
            models.UniqueConstraint(
                fields=["sender", "recipient", "created_at"],
                name="unique_message_timestamp",
            ),
        ]
```

**Index when**:
- Field appears in `filter()`, `exclude()`, `order_by()`
- Field is used in `JOIN` conditions (ForeignKey auto-indexed)
- Cardinality is high enough (don't index boolean with 99% True)

**Don't index**:
- Fields rarely queried
- Small tables (< 10k rows often faster with table scan)
- Frequently updated fields (index maintenance cost)

### Use Managers for Query Encapsulation

```python
class ActiveManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_active=True, deleted_at__isnull=True)


class ProjectQuerySet(models.QuerySet):
    def for_user(self, user):
        """Projects the user can access."""
        return self.filter(
            models.Q(organization__members=user) | models.Q(is_public=True)
        ).distinct()

    def with_stats(self):
        """Annotate with computed stats."""
        return self.annotate(
            task_count=Count("tasks"),
            completed_count=Count("tasks", filter=Q(tasks__status="done")),
        )


class Project(models.Model):
    # ...
    objects = ProjectQuerySet.as_manager()
    active = ActiveManager()

# Usage
projects = Project.objects.for_user(request.user).with_stats()
active_projects = Project.active.all()
```

---

## Query Optimization

### Avoiding N+1 Queries

The #1 performance killer in Django. **Every loop that accesses a relationship is suspect.**

```python
# BAD: N+1 query - 1 query for orders + N queries for users
orders = Order.objects.all()
for order in orders:
    print(order.user.email)  # Hits DB each iteration!

# GOOD: 2 queries total
orders = Order.objects.select_related("user").all()
for order in orders:
    print(order.user.email)  # Already loaded
```

### `select_related` vs `prefetch_related`

| Use Case | Method | SQL |
|----------|--------|-----|
| ForeignKey / OneToOne (single object) | `select_related` | JOIN |
| Reverse FK / ManyToMany (multiple objects) | `prefetch_related` | Separate query |

```python
# select_related: Follow FK forward (JOIN)
orders = Order.objects.select_related(
    "user",
    "user__profile",  # Chain through relationships
    "shipping_address",
).filter(status="pending")

# prefetch_related: Reverse FK or M2M (separate query, joined in Python)
users = User.objects.prefetch_related(
    "orders",  # Reverse FK
    "orders__items",  # Nested reverse FK
    "groups",  # M2M
)

# Combined: Common pattern
orders = Order.objects.select_related(
    "user",
    "user__profile",
).prefetch_related(
    "items",
    "items__product",
)
```

### Prefetch with Filtering

```python
from django.db.models import Prefetch

# Prefetch only what you need
users = User.objects.prefetch_related(
    Prefetch(
        "orders",
        queryset=Order.objects.filter(status="completed").order_by("-created_at")[:5],
        to_attr="recent_completed_orders",  # Access as list, not manager
    )
)

for user in users:
    for order in user.recent_completed_orders:  # List, not queryset
        print(order.total)
```

### Pagination Done Right

```python
# views.py - DRF handles pagination automatically with proper settings
class OrderListView(generics.ListAPIView):
    serializer_class = OrderSerializer
    pagination_class = PageNumberPagination

    def get_queryset(self):
        return (
            Order.objects
            .filter(user=self.request.user)
            .select_related("shipping_address")
            .prefetch_related("items__product")
            .order_by("-created_at")
        )

# settings.py
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 50,  # Reasonable default
}
```

**Cursor pagination** for large datasets or real-time data:

```python
from rest_framework.pagination import CursorPagination

class OrderCursorPagination(CursorPagination):
    page_size = 50
    ordering = "-created_at"  # Must be unique or include unique field
    cursor_query_param = "cursor"
```

### Filtering Best Practices

```python
# Use django-filter for complex filtering
import django_filters

class OrderFilter(django_filters.FilterSet):
    status = django_filters.ChoiceFilter(choices=OrderStatus.choices)
    min_total = django_filters.NumberFilter(field_name="total_cents", lookup_expr="gte")
    max_total = django_filters.NumberFilter(field_name="total_cents", lookup_expr="lte")
    created_after = django_filters.DateTimeFilter(field_name="created_at", lookup_expr="gte")
    created_before = django_filters.DateTimeFilter(field_name="created_at", lookup_expr="lte")

    class Meta:
        model = Order
        fields = ["status", "min_total", "max_total", "created_after", "created_before"]


class OrderListView(generics.ListAPIView):
    serializer_class = OrderSerializer
    filterset_class = OrderFilter
    filter_backends = [DjangoFilterBackend, OrderingFilter]
    ordering_fields = ["created_at", "total_cents"]
    ordering = ["-created_at"]
```

### Query Performance Checklist

```python
# DEBUG: Always check your queries
from django.db import connection

def debug_queries(func):
    def wrapper(*args, **kwargs):
        from django.db import reset_queries
        reset_queries()
        result = func(*args, **kwargs)
        for query in connection.queries:
            print(f"{query['time']}s: {query['sql'][:100]}")
        print(f"Total queries: {len(connection.queries)}")
        return result
    return wrapper
```

**Rules**:
1. List views: **2-4 queries max** (main + prefetches)
2. Detail views: **1-3 queries max**
3. Never query in a loop
4. Use `.only()` / `.defer()` for large text/blob fields you don't need
5. Use `.values()` / `.values_list()` when you don't need model instances

---

## Views & Business Logic

### Thin Views, Fat Services

Views handle HTTP concerns only:
- Parse request
- Validate input (via serializer)
- Call service
- Return response

```python
# views.py - THIN
class CreateOrderView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request):
        serializer = CreateOrderSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)

        order = OrderService.create_order(
            user=request.user,
            items=serializer.validated_data["items"],
            shipping_address=serializer.validated_data["shipping_address"],
        )

        return Response(
            OrderSerializer(order).data,
            status=status.HTTP_201_CREATED,
        )
```

```python
# services.py - FAT
class OrderService:
    @staticmethod
    def create_order(
        user: User,
        items: list[dict],
        shipping_address: dict,
    ) -> Order:
        """
        Create an order with validation, inventory check, and payment hold.

        Raises:
            InsufficientInventoryError: If any item is out of stock.
            PaymentError: If payment authorization fails.
        """
        # Validate inventory
        for item in items:
            product = Product.objects.get(id=item["product_id"])
            if product.stock < item["quantity"]:
                raise InsufficientInventoryError(product=product)

        # Calculate totals
        total_cents = sum(
            Product.objects.get(id=item["product_id"]).price_cents * item["quantity"]
            for item in items
        )

        # Create order in transaction
        with transaction.atomic():
            address = ShippingAddress.objects.create(user=user, **shipping_address)

            order = Order.objects.create(
                user=user,
                shipping_address=address,
                total_cents=total_cents,
                status=OrderStatus.PENDING,
            )

            for item in items:
                OrderItem.objects.create(
                    order=order,
                    product_id=item["product_id"],
                    quantity=item["quantity"],
                    unit_price_cents=Product.objects.get(id=item["product_id"]).price_cents,
                )

            # Decrement inventory
            for item in items:
                Product.objects.filter(id=item["product_id"]).update(
                    stock=F("stock") - item["quantity"]
                )

        # Async tasks for side effects
        send_order_confirmation.delay(order.id)
        notify_warehouse.delay(order.id)

        return order
```

### Service Layer Pattern

```
┌─────────────────────────────────────────────────────────────┐
│                         Views                                │
│         (HTTP parsing, auth, serialization)                  │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                       Services                               │
│    (Business logic, orchestration, transactions)             │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                    Models / Managers                         │
│              (Data access, simple queries)                   │
└─────────────────────────────────────────────────────────────┘
```

**Service Guidelines**:
- One service per domain (OrderService, PaymentService, InventoryService)
- Static methods or class methods (no instance state needed)
- Explicit parameters (no `request` objects)
- Return domain objects, not responses
- Raise domain exceptions, not HTTP exceptions

### Clear View Responsibilities

```python
# views.py responsibilities:
# 1. Authentication/Authorization
# 2. Request parsing
# 3. Input validation (serializers)
# 4. Calling services
# 5. Response formatting

class OrderDetailView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request, order_uid):
        # 1. Get object (or 404)
        order = get_object_or_404(
            Order.objects.select_related("user", "shipping_address"),
            uid=order_uid,
        )

        # 2. Check permissions
        if order.user != request.user:
            raise PermissionDenied("You can only view your own orders.")

        # 3. Return response
        return Response(OrderSerializer(order).data)

    def patch(self, request, order_uid):
        order = get_object_or_404(Order, uid=order_uid)

        if order.user != request.user:
            raise PermissionDenied()

        serializer = UpdateOrderSerializer(data=request.data, partial=True)
        serializer.is_valid(raise_exception=True)

        # Delegate to service
        updated_order = OrderService.update_order(
            order=order,
            **serializer.validated_data,
        )

        return Response(OrderSerializer(updated_order).data)
```

---

## Serializers

### Input vs Output Serializers

```python
# Separate concerns: what you accept vs what you return

# Input: strict, validated
class CreateOrderInputSerializer(serializers.Serializer):
    items = OrderItemInputSerializer(many=True, min_length=1)
    shipping_address = ShippingAddressInputSerializer()
    notes = serializers.CharField(max_length=500, required=False, allow_blank=True)

    def validate_items(self, items):
        product_ids = [item["product_id"] for item in items]
        if len(product_ids) != len(set(product_ids)):
            raise serializers.ValidationError("Duplicate products not allowed.")
        return items


# Output: complete, denormalized
class OrderOutputSerializer(serializers.ModelSerializer):
    user = UserSerializer(read_only=True)
    items = OrderItemOutputSerializer(many=True, read_only=True)
    shipping_address = ShippingAddressSerializer(read_only=True)
    total_dollars = serializers.DecimalField(max_digits=10, decimal_places=2, read_only=True)
    is_cancelable = serializers.BooleanField(read_only=True)

    class Meta:
        model = Order
        fields = [
            "uid", "status", "total_dollars", "is_cancelable",
            "user", "items", "shipping_address",
            "created_at", "updated_at",
        ]
```

### Serializer Performance

```python
# Avoid N+1 in serializers by ensuring prefetch in view

class OrderSerializer(serializers.ModelSerializer):
    items = OrderItemSerializer(many=True, read_only=True)  # Needs prefetch!
    user_email = serializers.CharField(source="user.email", read_only=True)  # Needs select_related!

    class Meta:
        model = Order
        fields = ["uid", "status", "user_email", "items"]

# In view - MUST match serializer's needs
def get_queryset(self):
    return Order.objects.select_related("user").prefetch_related("items")
```

---

## Error Handling

### Domain Exceptions

```python
# exceptions.py
class DomainException(Exception):
    """Base exception for business logic errors."""
    default_code = "error"
    default_message = "An error occurred."

    def __init__(self, message=None, code=None, details=None):
        self.message = message or self.default_message
        self.code = code or self.default_code
        self.details = details or {}
        super().__init__(self.message)


class InsufficientInventoryError(DomainException):
    default_code = "insufficient_inventory"
    default_message = "Requested quantity exceeds available stock."

    def __init__(self, product, requested=None, available=None):
        super().__init__(
            details={
                "product_id": str(product.uid),
                "product_name": product.name,
                "requested": requested,
                "available": available,
            }
        )


class PaymentDeclinedError(DomainException):
    default_code = "payment_declined"
    default_message = "Payment was declined by the processor."
```

### Exception Handler

```python
# api/exceptions.py
from rest_framework.views import exception_handler
from rest_framework.response import Response
from rest_framework import status

def custom_exception_handler(exc, context):
    # Handle DRF exceptions first
    response = exception_handler(exc, context)
    if response is not None:
        return response

    # Handle domain exceptions
    if isinstance(exc, DomainException):
        return Response(
            {
                "error": {
                    "code": exc.code,
                    "message": exc.message,
                    "details": exc.details,
                }
            },
            status=status.HTTP_400_BAD_REQUEST,
        )

    # Log unexpected exceptions
    logger.exception("Unhandled exception", exc_info=exc)
    return Response(
        {"error": {"code": "internal_error", "message": "An unexpected error occurred."}},
        status=status.HTTP_500_INTERNAL_SERVER_ERROR,
    )
```

---

## Security

### Authentication & Authorization

```python
# Permissions per-view, explicit
class OrderViewSet(viewsets.ModelViewSet):
    def get_permissions(self):
        if self.action in ["list", "retrieve"]:
            return [IsAuthenticated()]
        if self.action == "create":
            return [IsAuthenticated(), HasVerifiedEmail()]
        if self.action in ["update", "partial_update", "destroy"]:
            return [IsAuthenticated(), IsOrderOwner()]
        return [IsAdminUser()]

    def get_queryset(self):
        # Always scope to user - never trust URL params for ownership
        return Order.objects.filter(user=self.request.user)
```

### Input Validation

```python
# Trust nothing from the client
class TransferFundsSerializer(serializers.Serializer):
    amount_cents = serializers.IntegerField(min_value=1, max_value=100_000_00)
    recipient_id = serializers.UUIDField()

    def validate_recipient_id(self, value):
        if not User.objects.filter(uid=value, is_active=True).exists():
            raise serializers.ValidationError("Invalid recipient.")
        return value

    def validate(self, data):
        user = self.context["request"].user
        if user.balance_cents < data["amount_cents"]:
            raise serializers.ValidationError({"amount_cents": "Insufficient balance."})
        return data
```

### Rate Limiting

```python
# settings.py
REST_FRAMEWORK = {
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "100/hour",
        "user": "1000/hour",
    },
}

# Per-view throttling for sensitive endpoints
class LoginView(APIView):
    throttle_classes = [LoginRateThrottle]

class LoginRateThrottle(throttling.AnonRateThrottle):
    rate = "5/minute"
```

---

## Testing

### Test Structure

```python
# tests/test_services.py
import pytest
from decimal import Decimal

from apps.orders.services import OrderService
from apps.orders.exceptions import InsufficientInventoryError


@pytest.mark.django_db
class TestOrderService:
    def test_create_order_success(self, user, product_factory):
        """Order creation succeeds with valid items and sufficient stock."""
        product = product_factory(price_cents=1000, stock=10)

        order = OrderService.create_order(
            user=user,
            items=[{"product_id": product.id, "quantity": 2}],
            shipping_address={"street": "123 Main St", "city": "NYC", "zip": "10001"},
        )

        assert order.user == user
        assert order.total_cents == 2000
        assert order.items.count() == 1
        product.refresh_from_db()
        assert product.stock == 8

    def test_create_order_insufficient_inventory(self, user, product_factory):
        """Order creation fails when stock is insufficient."""
        product = product_factory(stock=1)

        with pytest.raises(InsufficientInventoryError) as exc_info:
            OrderService.create_order(
                user=user,
                items=[{"product_id": product.id, "quantity": 5}],
                shipping_address={"street": "123 Main St", "city": "NYC", "zip": "10001"},
            )

        assert exc_info.value.details["product_id"] == str(product.uid)
```

### Fixtures with Factory Boy

```python
# conftest.py
import pytest
from factory import Faker, LazyAttribute, SubFactory
from factory.django import DjangoModelFactory


class UserFactory(DjangoModelFactory):
    class Meta:
        model = "users.User"

    username = Faker("user_name")
    email = Faker("email")
    is_active = True


class ProductFactory(DjangoModelFactory):
    class Meta:
        model = "products.Product"

    name = Faker("word")
    price_cents = 1000
    stock = 100


@pytest.fixture
def user(db):
    return UserFactory()


@pytest.fixture
def product_factory(db):
    return ProductFactory
```

---

## Performance

### Database Optimization

```python
# Use bulk operations
Order.objects.bulk_create([Order(...) for _ in range(1000)])
Order.objects.bulk_update(orders, ["status"])

# Use F() expressions for atomic updates
from django.db.models import F
Product.objects.filter(id=product_id).update(stock=F("stock") - quantity)

# Use exists() instead of count() for existence checks
if Order.objects.filter(user=user, status="pending").exists():
    ...

# Use values/values_list when you don't need model instances
emails = User.objects.filter(is_active=True).values_list("email", flat=True)
```

### Caching

```python
from django.core.cache import cache

class ProductService:
    CACHE_TTL = 60 * 15  # 15 minutes

    @staticmethod
    def get_featured_products():
        cache_key = "featured_products"
        products = cache.get(cache_key)

        if products is None:
            products = list(
                Product.objects
                .filter(is_featured=True, is_active=True)
                .select_related("category")
                .order_by("-created_at")[:20]
            )
            cache.set(cache_key, products, ProductService.CACHE_TTL)

        return products

    @staticmethod
    def invalidate_featured_cache():
        cache.delete("featured_products")
```

### Async Tasks for Heavy Operations

```python
# tasks.py
from celery import shared_task

@shared_task(bind=True, max_retries=3, default_retry_delay=60)
def send_order_confirmation(self, order_id: int):
    """Send order confirmation email."""
    try:
        order = Order.objects.select_related("user").get(id=order_id)
        EmailService.send_order_confirmation(order)
    except Order.DoesNotExist:
        logger.warning(f"Order {order_id} not found for confirmation email")
    except EmailError as exc:
        raise self.retry(exc=exc)


# In service - fire and forget
send_order_confirmation.delay(order.id)
```

---

## Migrations

### Zero-Downtime Migration Strategy

Migrations in production must be **backwards compatible**. The old code must work with the new schema during deployment.

```python
# DANGEROUS: Renaming a column directly
class Migration(migrations.Migration):
    operations = [
        migrations.RenameField("Order", "total", "total_cents"),  # OLD CODE BREAKS!
    ]

# SAFE: Three-phase approach
# Phase 1: Add new column (deploy)
class Migration(migrations.Migration):
    operations = [
        migrations.AddField("Order", "total_cents", models.IntegerField(null=True)),
    ]

# Phase 2: Backfill data + dual-write in code (deploy)
# - Update code to write to both columns
# - Run data migration to copy existing data

# Phase 3: Remove old column (after all code uses new column)
class Migration(migrations.Migration):
    operations = [
        migrations.RemoveField("Order", "total"),
    ]
```

### Safe Schema Changes

| Operation | Safe? | Notes |
|-----------|-------|-------|
| Add nullable column | Yes | No lock, instant |
| Add column with default | Caution | PostgreSQL 11+ is instant, older versions lock table |
| Remove column | Yes | But remove from code first! |
| Rename column | No | Use add/copy/remove pattern |
| Add index | Caution | Use `CONCURRENTLY` |
| Change column type | No | Usually requires new column |
| Add NOT NULL | No | Must backfill first |

### Concurrent Index Creation

```python
# migrations/0042_add_email_index.py
from django.contrib.postgres.operations import AddIndexConcurrently
from django.db import migrations, models

class Migration(migrations.Migration):
    atomic = False  # Required for CONCURRENTLY

    dependencies = [
        ("users", "0041_previous"),
    ]

    operations = [
        AddIndexConcurrently(
            model_name="user",
            index=models.Index(fields=["email"], name="users_email_idx"),
        ),
    ]
```

### Data Migrations

```python
# migrations/0043_backfill_total_cents.py
from django.db import migrations

def forwards(apps, schema_editor):
    Order = apps.get_model("orders", "Order")

    # Batch updates to avoid memory issues
    batch_size = 1000
    orders = Order.objects.filter(total_cents__isnull=True)

    while True:
        batch = list(orders[:batch_size])
        if not batch:
            break

        for order in batch:
            order.total_cents = int(order.total * 100)

        Order.objects.bulk_update(batch, ["total_cents"])

def backwards(apps, schema_editor):
    pass  # Data migration - no backwards

class Migration(migrations.Migration):
    dependencies = [
        ("orders", "0042_add_total_cents"),
    ]

    operations = [
        migrations.RunPython(forwards, backwards),
    ]
```

### Migration Best Practices

1. **One logical change per migration** - Easier to debug and rollback
2. **Test migrations on production-like data** - Small datasets hide performance issues
3. **Never edit applied migrations** - Create new ones instead
4. **Use `--plan` to preview** - `python manage.py migrate --plan`
5. **Squash old migrations** - Keep history manageable

```bash
# Squash migrations 0001 through 0050
python manage.py squashmigrations myapp 0001 0050
```

---

## Transactions

### Atomic Operations

```python
from django.db import transaction

# Decorator - entire function is atomic
@transaction.atomic
def transfer_funds(from_account, to_account, amount):
    from_account.balance -= amount
    from_account.save()

    to_account.balance += amount
    to_account.save()
    # Both succeed or both fail

# Context manager - more control
def create_order_with_items(user, items):
    try:
        with transaction.atomic():
            order = Order.objects.create(user=user, status="pending")

            for item in items:
                OrderItem.objects.create(order=order, **item)

            if not items:
                raise ValidationError("Order must have items")

            return order
    except IntegrityError:
        # Handle constraint violation
        raise OrderCreationError("Failed to create order")
```

### Nested Transactions with Savepoints

```python
from django.db import transaction

def complex_operation():
    with transaction.atomic():  # Outer transaction
        Order.objects.create(...)

        try:
            with transaction.atomic():  # Savepoint
                # This can fail independently
                Payment.objects.create(...)
                charge_credit_card()  # May raise
        except PaymentError:
            # Savepoint rolled back, outer transaction continues
            Order.objects.filter(...).update(status="payment_failed")

        # Outer transaction commits
```

### Select for Update (Row Locking)

```python
from django.db import transaction

def decrement_inventory(product_id, quantity):
    """Safely decrement inventory with row-level lock."""
    with transaction.atomic():
        # Lock the row - other transactions wait
        product = (
            Product.objects
            .select_for_update()
            .get(id=product_id)
        )

        if product.stock < quantity:
            raise InsufficientInventoryError()

        product.stock -= quantity
        product.save()

        return product

# With NOWAIT - fail immediately if locked
def try_reserve_inventory(product_id, quantity):
    try:
        with transaction.atomic():
            product = (
                Product.objects
                .select_for_update(nowait=True)
                .get(id=product_id)
            )
            # Process...
    except DatabaseError:
        raise ProductLockedError("Product is being modified")

# SKIP LOCKED - skip locked rows (for job queues)
def get_next_job():
    with transaction.atomic():
        job = (
            Job.objects
            .filter(status="pending")
            .select_for_update(skip_locked=True)
            .first()
        )
        if job:
            job.status = "processing"
            job.save()
        return job
```

### Avoiding Race Conditions

```python
# BAD: Race condition
def like_post(post_id, user):
    post = Post.objects.get(id=post_id)
    post.like_count += 1  # Read-modify-write is not atomic!
    post.save()

# GOOD: Atomic update with F()
from django.db.models import F

def like_post(post_id, user):
    Post.objects.filter(id=post_id).update(like_count=F("like_count") + 1)

# GOOD: With validation using select_for_update
def like_post(post_id, user):
    with transaction.atomic():
        post = Post.objects.select_for_update().get(id=post_id)

        if Like.objects.filter(post=post, user=user).exists():
            raise AlreadyLikedError()

        Like.objects.create(post=post, user=user)
        post.like_count = F("like_count") + 1
        post.save(update_fields=["like_count"])
```

### Transaction Hooks

```python
from django.db import transaction

def create_order(user, items):
    with transaction.atomic():
        order = Order.objects.create(user=user)

        # Only runs if transaction commits successfully
        transaction.on_commit(lambda: send_order_confirmation.delay(order.id))
        transaction.on_commit(lambda: notify_warehouse.delay(order.id))

        # If this fails, on_commit callbacks never run
        for item in items:
            OrderItem.objects.create(order=order, **item)

        return order
```

---

## Celery Deep Dive

### Task Design Principles

```python
from celery import shared_task

# 1. IDEMPOTENT: Safe to run multiple times
@shared_task
def process_payment(order_id):
    order = Order.objects.get(id=order_id)

    # Check if already processed - idempotency!
    if order.payment_status == "completed":
        return {"status": "already_processed"}

    # Use idempotency key with payment provider
    result = payment_gateway.charge(
        amount=order.total_cents,
        idempotency_key=f"order-{order.uid}",
    )

    order.payment_status = "completed"
    order.save()
    return {"status": "success"}

# 2. ATOMIC: Pass IDs, not objects (objects can be stale)
@shared_task
def send_notification(user_id, message):  # NOT user object!
    user = User.objects.get(id=user_id)
    NotificationService.send(user, message)

# 3. RETRIABLE: Handle transient failures
@shared_task(
    bind=True,
    max_retries=5,
    default_retry_delay=60,
    autoretry_for=(ConnectionError, TimeoutError),
    retry_backoff=True,  # Exponential: 60, 120, 240, 480, 960
    retry_backoff_max=600,  # Cap at 10 minutes
    retry_jitter=True,  # Add randomness to prevent thundering herd
)
def sync_to_external_api(self, record_id):
    record = Record.objects.get(id=record_id)
    external_api.sync(record)
```

### Task Routing and Queues

```python
# settings.py
CELERY_TASK_ROUTES = {
    # High priority - separate workers
    "apps.payments.tasks.*": {"queue": "payments"},

    # CPU-intensive - limited concurrency
    "apps.reports.tasks.*": {"queue": "reports"},

    # I/O bound - high concurrency OK
    "apps.notifications.tasks.*": {"queue": "notifications"},

    # Default queue
    "apps.*": {"queue": "default"},
}

CELERY_TASK_QUEUES = {
    "payments": {"exchange": "payments", "routing_key": "payments"},
    "reports": {"exchange": "reports", "routing_key": "reports"},
    "notifications": {"exchange": "notifications", "routing_key": "notifications"},
    "default": {"exchange": "default", "routing_key": "default"},
}
```

```bash
# Run workers for specific queues
celery -A config worker -Q payments -c 2  # 2 workers for payments
celery -A config worker -Q reports -c 1   # 1 worker for heavy reports
celery -A config worker -Q notifications,default -c 10  # 10 for I/O tasks
```

### Dead Letter Queue Pattern

```python
# tasks.py
from celery import shared_task
from celery.exceptions import MaxRetriesExceededError

@shared_task(bind=True, max_retries=3)
def process_webhook(self, webhook_id):
    try:
        webhook = Webhook.objects.get(id=webhook_id)
        process(webhook)
    except TransientError as exc:
        raise self.retry(exc=exc)
    except MaxRetriesExceededError:
        # Move to dead letter queue
        move_to_dlq.delay(webhook_id, error=str(exc))
    except PermanentError as exc:
        # Don't retry - move directly to DLQ
        move_to_dlq.delay(webhook_id, error=str(exc))


@shared_task
def move_to_dlq(item_id, error):
    """Store failed items for manual review."""
    DeadLetterItem.objects.create(
        item_type="webhook",
        item_id=item_id,
        error=error,
        created_at=timezone.now(),
    )
    alert_ops_team(f"Item {item_id} moved to DLQ: {error}")
```

### Task Monitoring and Visibility

```python
# tasks.py - Add structured logging
import structlog
from celery import shared_task

logger = structlog.get_logger(__name__)

@shared_task(bind=True)
def process_order(self, order_id):
    log = logger.bind(
        task_id=self.request.id,
        order_id=order_id,
    )

    log.info("task_started")

    try:
        order = Order.objects.get(id=order_id)
        log = log.bind(user_id=order.user_id)

        result = _process(order)

        log.info("task_completed", result=result)
        return result

    except Exception as exc:
        log.exception("task_failed", error=str(exc))
        raise


# Task time limits
@shared_task(
    time_limit=300,  # Hard kill after 5 minutes
    soft_time_limit=240,  # Raise SoftTimeLimitExceeded after 4 minutes
)
def long_running_task(data):
    try:
        process(data)
    except SoftTimeLimitExceeded:
        # Clean up and exit gracefully
        cleanup()
        raise
```

### Celery Beat Scheduling

```python
# settings.py
from celery.schedules import crontab

CELERY_BEAT_SCHEDULE = {
    "cleanup-expired-sessions": {
        "task": "apps.users.tasks.cleanup_expired_sessions",
        "schedule": crontab(hour=3, minute=0),  # Daily at 3 AM
    },
    "send-daily-digest": {
        "task": "apps.notifications.tasks.send_daily_digest",
        "schedule": crontab(hour=8, minute=0, day_of_week="1-5"),  # Weekdays 8 AM
    },
    "sync-inventory": {
        "task": "apps.inventory.tasks.sync_inventory",
        "schedule": 300.0,  # Every 5 minutes
    },
}
```

### Testing Celery Tasks

```python
# tests/test_tasks.py
import pytest
from unittest.mock import patch

from apps.orders.tasks import process_order

@pytest.mark.django_db
class TestProcessOrder:
    def test_processes_order_successfully(self, order_factory):
        order = order_factory(status="pending")

        # Run synchronously in tests
        result = process_order.apply(args=[order.id]).get()

        order.refresh_from_db()
        assert order.status == "processed"
        assert result["status"] == "success"

    def test_retries_on_transient_error(self, order_factory):
        order = order_factory()

        with patch("apps.orders.tasks.external_api") as mock_api:
            mock_api.side_effect = ConnectionError("Network error")

            with pytest.raises(ConnectionError):
                process_order.apply(args=[order.id]).get()

            # Verify retry was scheduled
            assert mock_api.call_count == 1  # Initial attempt
```

---

## Signals

### When to Use Signals (Rarely)

Signals are **implicit** and make code harder to follow. Use them only for:
- Cross-app decoupling (app A shouldn't import app B)
- Framework hooks (user login/logout)
- Audit logging

```python
# GOOD USE: Audit logging - truly cross-cutting concern
from django.db.models.signals import post_save, post_delete
from django.dispatch import receiver

@receiver(post_save)
@receiver(post_delete)
def audit_log(sender, instance, **kwargs):
    if not hasattr(instance, "_audit_enabled"):
        return

    AuditLog.objects.create(
        model_name=sender.__name__,
        object_id=instance.pk,
        action="save" if kwargs.get("created") else "update",
        user=get_current_user(),  # Thread-local
        changes=get_changes(instance),
    )

# GOOD USE: Cross-app notification without coupling
# apps/orders/signals.py
order_completed = Signal()  # Custom signal

# apps/orders/services.py
def complete_order(order):
    order.status = "completed"
    order.save()
    order_completed.send(sender=Order, order=order)

# apps/notifications/handlers.py
@receiver(order_completed)
def send_order_notification(sender, order, **kwargs):
    NotificationService.send(order.user, "Order completed!")

# apps/analytics/handlers.py
@receiver(order_completed)
def track_order_completion(sender, order, **kwargs):
    analytics.track("order_completed", order_id=order.id)
```

### When NOT to Use Signals

```python
# BAD: Business logic in signals - hidden, hard to test
@receiver(post_save, sender=Order)
def process_order_on_save(sender, instance, created, **kwargs):
    if created:
        charge_payment(instance)  # Side effect hidden from caller!
        send_confirmation_email(instance)
        update_inventory(instance)

# GOOD: Explicit service method
class OrderService:
    @staticmethod
    def create_order(user, items) -> Order:
        order = Order.objects.create(user=user, items=items)
        PaymentService.charge(order)
        EmailService.send_confirmation(order)
        InventoryService.reserve(order)
        return order
```

### Signal Best Practices

```python
# 1. Always use dispatch_uid to prevent duplicate registration
@receiver(post_save, sender=User, dispatch_uid="create_user_profile")
def create_user_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)

# 2. Keep signal handlers fast - offload to Celery
@receiver(post_save, sender=Order)
def notify_order_created(sender, instance, created, **kwargs):
    if created:
        # Don't do this synchronously!
        notify_order.delay(instance.id)  # Celery task

# 3. Handle exceptions - one handler failing shouldn't break others
@receiver(post_save, sender=Order)
def safe_signal_handler(sender, instance, **kwargs):
    try:
        external_api.sync(instance)
    except Exception:
        logger.exception("Failed to sync order", order_id=instance.id)
        # Don't re-raise - let other handlers run

# 4. Document signal connections
# apps/notifications/apps.py
class NotificationsConfig(AppConfig):
    name = "apps.notifications"

    def ready(self):
        # Import here to register signal handlers
        from . import handlers  # noqa: F401
```

---

## API Versioning

### URL-Based Versioning (Recommended)

```python
# config/urls.py
urlpatterns = [
    path("api/v1/", include("apps.api.v1.urls")),
    path("api/v2/", include("apps.api.v2.urls")),
]

# apps/api/v1/urls.py
urlpatterns = [
    path("orders/", OrderListViewV1.as_view()),
    path("orders/<uuid:uid>/", OrderDetailViewV1.as_view()),
]

# apps/api/v2/urls.py
urlpatterns = [
    path("orders/", OrderListViewV2.as_view()),  # Different serializer/logic
    path("orders/<uuid:uid>/", OrderDetailViewV2.as_view()),
]
```

### Versioned Serializers

```python
# apps/api/v1/serializers.py
class OrderSerializerV1(serializers.ModelSerializer):
    # Old format - total as float dollars
    total = serializers.FloatField(source="total_dollars")

    class Meta:
        model = Order
        fields = ["id", "status", "total", "created_at"]

# apps/api/v2/serializers.py
class OrderSerializerV2(serializers.ModelSerializer):
    # New format - total as integer cents
    total_cents = serializers.IntegerField()
    # Added fields
    currency = serializers.CharField()
    items = OrderItemSerializer(many=True)

    class Meta:
        model = Order
        fields = ["uid", "status", "total_cents", "currency", "items", "created_at"]
```

### Deprecation Strategy

```python
# middleware.py
import warnings
from django.utils import timezone

class APIDeprecationMiddleware:
    DEPRECATED_VERSIONS = {
        "v1": {
            "sunset_date": "2024-06-01",
            "message": "API v1 is deprecated. Please migrate to v2.",
        },
    }

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        response = self.get_response(request)

        # Check if deprecated version
        for version, info in self.DEPRECATED_VERSIONS.items():
            if f"/api/{version}/" in request.path:
                response["Deprecation"] = info["sunset_date"]
                response["Sunset"] = info["sunset_date"]
                response["X-API-Warn"] = info["message"]

        return response

# views.py - Log deprecated endpoint usage
class DeprecatedViewMixin:
    deprecation_message = "This endpoint is deprecated"

    def dispatch(self, request, *args, **kwargs):
        logger.warning(
            "deprecated_endpoint_used",
            path=request.path,
            user_id=request.user.id if request.user.is_authenticated else None,
            message=self.deprecation_message,
        )
        return super().dispatch(request, *args, **kwargs)
```

### Header-Based Versioning (Alternative)

```python
# settings.py
REST_FRAMEWORK = {
    "DEFAULT_VERSIONING_CLASS": "rest_framework.versioning.AcceptHeaderVersioning",
    "DEFAULT_VERSION": "1.0",
    "ALLOWED_VERSIONS": ["1.0", "2.0"],
    "VERSION_PARAM": "version",
}

# views.py
class OrderView(APIView):
    def get(self, request):
        if request.version == "2.0":
            serializer = OrderSerializerV2(orders, many=True)
        else:
            serializer = OrderSerializerV1(orders, many=True)
        return Response(serializer.data)
```

---

## Logging & Observability

### Structured Logging with Structlog

```python
# settings.py
import structlog

LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "json": {
            "()": structlog.stdlib.ProcessorFormatter,
            "processor": structlog.processors.JSONRenderer(),
        },
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": "json",
        },
    },
    "root": {
        "handlers": ["console"],
        "level": "INFO",
    },
}

structlog.configure(
    processors=[
        structlog.contextvars.merge_contextvars,
        structlog.stdlib.filter_by_level,
        structlog.stdlib.add_logger_name,
        structlog.stdlib.add_log_level,
        structlog.stdlib.PositionalArgumentsFormatter(),
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.StackInfoRenderer(),
        structlog.processors.format_exc_info,
        structlog.processors.UnicodeDecoder(),
        structlog.stdlib.ProcessorFormatter.wrap_for_formatter,
    ],
    logger_factory=structlog.stdlib.LoggerFactory(),
    cache_logger_on_first_use=True,
)
```

### Correlation IDs for Request Tracing

```python
# middleware.py
import uuid
import structlog
from contextvars import ContextVar

correlation_id: ContextVar[str] = ContextVar("correlation_id", default="")

class CorrelationIdMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        # Get from header or generate new
        cid = request.headers.get("X-Correlation-ID", str(uuid.uuid4()))
        correlation_id.set(cid)

        # Bind to structlog context
        structlog.contextvars.bind_contextvars(correlation_id=cid)

        response = self.get_response(request)
        response["X-Correlation-ID"] = cid

        return response

# Usage in any module
logger = structlog.get_logger(__name__)
logger.info("processing_order", order_id=123)
# Output: {"correlation_id": "abc-123", "order_id": 123, "event": "processing_order", ...}
```

### What to Log

```python
import structlog

logger = structlog.get_logger(__name__)

class OrderService:
    @staticmethod
    def create_order(user, items):
        log = logger.bind(user_id=user.id, item_count=len(items))

        # LOG: Business events
        log.info("order_creation_started")

        try:
            order = Order.objects.create(user=user)
            log = log.bind(order_id=order.id)

            for item in items:
                OrderItem.objects.create(order=order, **item)

            # LOG: Success with metrics
            log.info(
                "order_created",
                total_cents=order.total_cents,
                processing_time_ms=elapsed_ms,
            )

            return order

        except InsufficientInventoryError as e:
            # LOG: Expected business errors (warning)
            log.warning("order_creation_failed", reason="insufficient_inventory", product_id=e.product_id)
            raise

        except Exception as e:
            # LOG: Unexpected errors (error with stack trace)
            log.exception("order_creation_error", error=str(e))
            raise
```

### Logging Checklist

| Log Level | When to Use | Example |
|-----------|-------------|---------|
| `DEBUG` | Development diagnostics | Query details, variable values |
| `INFO` | Business events | Order created, user logged in |
| `WARNING` | Expected issues | Rate limited, invalid input |
| `ERROR` | Unexpected failures | Database connection failed |
| `CRITICAL` | System unusable | Can't connect to message broker |

**Always Include**:
- Correlation/Request ID
- User ID (if authenticated)
- Entity IDs (order_id, product_id)
- Duration for timed operations

**Never Include**:
- Passwords, tokens, API keys
- Full credit card numbers
- Personal health information
- Raw request bodies (may contain PII)

---

## Soft Deletes

### Implementation Pattern

```python
# models.py
from django.db import models
from django.utils import timezone

class SoftDeleteManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(deleted_at__isnull=True)

class SoftDeleteModel(models.Model):
    """Mixin for soft-deletable models."""
    deleted_at = models.DateTimeField(null=True, blank=True, db_index=True)

    objects = SoftDeleteManager()
    all_objects = models.Manager()  # Include deleted

    class Meta:
        abstract = True

    def delete(self, using=None, keep_parents=False):
        """Soft delete - set deleted_at timestamp."""
        self.deleted_at = timezone.now()
        self.save(update_fields=["deleted_at"])

    def hard_delete(self, using=None, keep_parents=False):
        """Actually delete from database."""
        super().delete(using=using, keep_parents=keep_parents)

    def restore(self):
        """Restore a soft-deleted record."""
        self.deleted_at = None
        self.save(update_fields=["deleted_at"])

    @property
    def is_deleted(self):
        return self.deleted_at is not None


# Usage
class Order(SoftDeleteModel, TimeStampedModel):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    # ...

# Queries
Order.objects.all()  # Only non-deleted
Order.all_objects.all()  # Including deleted
Order.all_objects.filter(deleted_at__isnull=False)  # Only deleted
```

### Gotchas and Solutions

```python
# GOTCHA 1: Unique constraints include deleted records
class Product(SoftDeleteModel):
    sku = models.CharField(max_length=50, unique=True)  # Problem!

# SOLUTION: Partial unique index
class Product(SoftDeleteModel):
    sku = models.CharField(max_length=50)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["sku"],
                condition=Q(deleted_at__isnull=True),
                name="unique_active_sku",
            ),
        ]

# GOTCHA 2: Foreign keys to soft-deleted records
class OrderItem(models.Model):
    order = models.ForeignKey(Order, on_delete=models.CASCADE)
    product = models.ForeignKey(Product, on_delete=models.PROTECT)  # What if product is soft-deleted?

# SOLUTION: Allow FK to deleted, check in business logic
class OrderService:
    @staticmethod
    def add_item(order, product_id, quantity):
        product = Product.objects.get(id=product_id)  # Excludes deleted
        # OR explicitly
        product = Product.all_objects.get(id=product_id)
        if product.is_deleted:
            raise ProductUnavailableError()

# GOTCHA 3: Cascade soft delete to related objects
# SOLUTION: Override delete to handle relations

class Order(SoftDeleteModel):
    def delete(self, *args, **kwargs):
        # Soft delete related items too
        self.items.update(deleted_at=timezone.now())
        super().delete(*args, **kwargs)
```

### Admin Integration

```python
# admin.py
from django.contrib import admin

class SoftDeleteAdmin(admin.ModelAdmin):
    """Admin mixin for soft-deletable models."""

    def get_queryset(self, request):
        # Show all records in admin, including deleted
        return self.model.all_objects.all()

    list_display = [..., "is_deleted"]
    list_filter = [..., ("deleted_at", admin.EmptyFieldListFilter)]

    actions = ["soft_delete", "restore", "hard_delete"]

    @admin.action(description="Soft delete selected")
    def soft_delete(self, request, queryset):
        queryset.update(deleted_at=timezone.now())

    @admin.action(description="Restore selected")
    def restore(self, request, queryset):
        queryset.update(deleted_at=None)

    @admin.action(description="Permanently delete selected")
    def hard_delete(self, request, queryset):
        queryset.delete()  # Calls real delete
```

---

## Settings & Secrets

### Environment-Based Configuration (12-Factor)

```python
# settings/base.py
import environ

BASE_DIR = Path(__file__).resolve().parent.parent.parent

env = environ.Env(
    DEBUG=(bool, False),
    ALLOWED_HOSTS=(list, []),
    REDIS_URL=(str, "redis://localhost:6379/0"),
)

# Read .env file if it exists
environ.Env.read_env(BASE_DIR / ".env")

# NEVER hardcode secrets
SECRET_KEY = env("SECRET_KEY")  # Required, will error if missing
DEBUG = env("DEBUG")
ALLOWED_HOSTS = env("ALLOWED_HOSTS")

# Database - use DATABASE_URL (12-factor style)
DATABASES = {
    "default": env.db("DATABASE_URL", default="postgresql://lucy:lucy@localhost:5432/lucy"),
}
DATABASES["default"]["CONN_MAX_AGE"] = 600
DATABASES["default"]["CONN_HEALTH_CHECKS"] = True

# Redis
CACHES = {
    "default": {
        "BACKEND": "django_redis.cache.RedisCache",
        "LOCATION": env("REDIS_URL"),
    }
}

# External APIs - all from environment
STRIPE_SECRET_KEY = env("STRIPE_SECRET_KEY", default="")
SENDGRID_API_KEY = env("SENDGRID_API_KEY", default="")
TWILIO_AUTH_TOKEN = env("TWILIO_AUTH_TOKEN", default="")
```

### Settings Organization

```
config/
├── settings/
│   ├── __init__.py
│   ├── base.py          # Shared settings
│   ├── development.py   # Local dev overrides
│   ├── staging.py       # Staging environment
│   ├── production.py    # Production (strictest)
│   └── test.py          # Test overrides
```

```python
# settings/development.py
from .base import *  # noqa

DEBUG = True
ALLOWED_HOSTS = ["*"]

# More verbose logging
LOGGING["loggers"]["apps"] = {
    "level": "DEBUG",
    "handlers": ["console"],
}

# Disable security features for local dev
SECURE_SSL_REDIRECT = False
SESSION_COOKIE_SECURE = False
CSRF_COOKIE_SECURE = False

# settings/production.py
from .base import *  # noqa

DEBUG = False
ALLOWED_HOSTS = env("ALLOWED_HOSTS")

# Security hardening
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True
X_FRAME_OPTIONS = "DENY"
```

### Secrets Management

```python
# For AWS Secrets Manager
import boto3
from botocore.exceptions import ClientError
import json

def get_secret(secret_name: str) -> dict:
    """Fetch secret from AWS Secrets Manager."""
    client = boto3.client("secretsmanager")
    try:
        response = client.get_secret_value(SecretId=secret_name)
        return json.loads(response["SecretString"])
    except ClientError as e:
        raise RuntimeError(f"Failed to fetch secret {secret_name}: {e}")

# settings/production.py
if env.bool("USE_AWS_SECRETS", default=False):
    secrets = get_secret(env("AWS_SECRET_NAME"))
    SECRET_KEY = secrets["django_secret_key"]
    DATABASES["default"]["PASSWORD"] = secrets["db_password"]
    STRIPE_SECRET_KEY = secrets["stripe_secret_key"]

# For local development, use .env file
# .env (NEVER commit this file!)
SECRET_KEY=your-secret-key-here
DB_PASSWORD=your-db-password
STRIPE_SECRET_KEY=sk_test_xxx
```

### Configuration Validation

```python
# settings/base.py
from django.core.exceptions import ImproperlyConfigured

# django-environ raises ImproperlyConfigured automatically for required vars
# Simply omit the default to make a variable required:
SECRET_KEY = env("SECRET_KEY")  # Fails loudly if SECRET_KEY is not set

# Validate at startup
def validate_settings():
    """Run at app startup to catch config issues early."""
    errors = []

    if not SECRET_KEY or SECRET_KEY == "change-me":
        errors.append("SECRET_KEY must be set to a secure value")

    if DATABASES["default"]["PASSWORD"] == "":
        errors.append("Database password is required")

    if errors:
        raise ImproperlyConfigured("\n".join(errors))

# apps/core/apps.py
class CoreConfig(AppConfig):
    name = "apps.core"

    def ready(self):
        from django.conf import settings
        if not settings.DEBUG:
            validate_settings()
```

---

## Senior Engineer Rule of Thumb

### The 5-Second Rule
> If another engineer can't understand what a function does in 5 seconds of reading its signature and docstring, refactor it.

### The Blast Radius Principle
> Every function should have the smallest possible blast radius. A bug in `calculate_tax()` shouldn't be able to delete orders.

### The Predictability Law
> Functions should do exactly what their name says. `get_user()` shouldn't send emails. `create_order()` shouldn't charge credit cards unless named `create_and_charge_order()`.

### The Explicit Dependencies Rule
> If a service needs something, it takes it as a parameter. No reaching into `request`, no global state, no hidden dependencies.

```python
# BAD: Hidden dependency
class OrderService:
    def create_order(self, items):
        user = get_current_user()  # Where does this come from?
        ...

# GOOD: Explicit
class OrderService:
    @staticmethod
    def create_order(user: User, items: list[dict]) -> Order:
        ...
```

### The Single Query View Rule
> A view that makes more than 5 database queries is a code smell. Profile it.

### The "Would I Page Myself" Test
> Before deploying, ask: "If this breaks at 3 AM, would I understand the error message and know how to fix it?" If not, add better logging and error messages.

### The Strangler Fig Pattern
> When refactoring legacy code, don't rewrite. Wrap the old code with new interfaces, gradually replacing piece by piece.

### The "Delete It" Principle
> The best code is no code. Before adding a feature, ask if it's truly necessary. Before adding a dependency, consider the maintenance burden.

---

## Quick Reference

### Query Optimization Checklist
- [ ] `select_related` for all ForeignKey accesses in serializers/templates
- [ ] `prefetch_related` for all reverse FK / M2M accesses
- [ ] Pagination on all list endpoints
- [ ] Indexes on filtered/ordered fields
- [ ] No queries in loops

### View Checklist
- [ ] Authentication/permission classes defined
- [ ] Queryset scoped to user where applicable
- [ ] Input validated via serializer
- [ ] Business logic delegated to service
- [ ] Proper HTTP status codes

### Service Checklist
- [ ] No `request` object access
- [ ] Explicit parameters
- [ ] Domain exceptions, not HTTP exceptions
- [ ] Transactions for multi-model operations
- [ ] Async tasks for side effects

### Security Checklist
- [ ] Rate limiting on auth endpoints
- [ ] Input validation on all fields
- [ ] Ownership checks on resource access
- [ ] No sensitive data in logs
- [ ] HTTPS enforced in production
