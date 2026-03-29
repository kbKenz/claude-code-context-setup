---
paths:
  - "[all-source-file-patterns]"
last_updated: "[today]"
---

# Anti-Patterns

<!-- Populated from accepted issues in the project review. Each anti-pattern includes
     a WRONG and CORRECT example from the actual codebase patterns. -->

<!-- Cross-references: security anti-patterns → security.md, architecture → architecture.md -->

## [Category 1 — e.g., Serializer Side Effects]

```python
# ❌ Side effects in validation layer
class ItemSerializer(Serializer):
    def create(self, data):
        item = super().create(data)
        send_notification(item)  # Side effect!
        return item

# ✅ Validation only — service handles side effects
class ItemSerializer(Serializer):
    def validate(self, data):
        return data
```

## [Category 2 — e.g., Unvalidated External Input]

```python
# ❌ Trusting external input directly
item.category = api_response.content

# ✅ Validate against known values
VALID_CATEGORIES = ["type_a", "type_b", "type_c"]
category = api_response.content.strip().lower()
item.category = category if category in VALID_CATEGORIES else "default"
```

## [Category 3 — e.g., Environment Conditionals]

```python
# ❌ Environment checks in code
if os.environ.get('ENV') == 'staging':
    return mock_result()

# ✅ Use settings flags
if settings.SKIP_EXPENSIVE_PROCESSING:
    return mock_result()
```
