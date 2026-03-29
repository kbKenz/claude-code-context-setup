---
paths:
  - "[view/controller patterns]"
  - "[service patterns]"
  - "[serializer/schema patterns]"
last_updated: "[today]"
---

# Architecture Rules

<!-- Customize based on detected layer separation and framework patterns. -->

## Views / Controllers (Thin)
- Parse request parameters
- Call services for data
- Return serialized response
- NO business logic — delegate to services

## Services (All Logic)
- All business logic lives here
- Orchestrate operations, handle transactions
- Raise domain exceptions
- Accept explicit parameters (no request objects)

## Models / Schemas (Data Only)
- Define data schema and relationships
- Simple queries only (find by ID, basic filters)
- NO business rules or side effects

## Serializers / Validators (Validation Only)
- Validate input, format output
- NO side effects, NO business logic

## Examples

```python
# ❌ Fat controller with business logic
class UserView(APIView):
    def post(self, request):
        user = User.objects.create(**request.data)
        send_welcome_email(user)          # Logic in view!
        create_default_settings(user)     # More logic!
        return Response(serialize(user))

# ✅ Thin controller delegating to service
class UserView(APIView):
    def post(self, request):
        serializer = UserCreateSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        result = UserService().create_user(serializer.validated_data)
        return Response({"data": result})
```

## Data Flow

```
Request → Auth Middleware → Controller/View → Service → Model/ORM → Database → Response
```
