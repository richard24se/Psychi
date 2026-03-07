# Feature Flags 🚩

> Feature flags para deployment gradual y A/B testing.

---

## Implementación Simple

```python
class FeatureFlags:
    def __init__(self):
        self.flags = {}
    
    def is_enabled(self, flag: str, user_id: str = None) -> bool:
        flag_config = self.flags.get(flag, {})
        
        if not flag_config.get('enabled', False):
            return False
        
        # Percentage rollout
        if 'percentage' in flag_config and user_id:
            return hash(f"{flag}:{user_id}") % 100 < flag_config['percentage']
        
        # User allowlist
        if 'users' in flag_config:
            return user_id in flag_config['users']
        
        return True

flags = FeatureFlags()
if flags.is_enabled('new_checkout', user_id='123'):
    return new_checkout()
else:
    return old_checkout()
```

---

## Herramientas

| Tool | Tipo |
|------|------|
| LaunchDarkly | SaaS (enterprise) |
| Unleash | Open source |
| Flagsmith | Open source + SaaS |
| ConfigCat | SaaS |
| Feature flags in DB | DIY |

---

## Conceptos Relacionados

- [[Blue-Green and Canary Deployments]] - Deployments
- [[A/B Testing]] - A/B testing
- [[DevSecOps Pipeline]] - CI/CD

---

*"Ship code behind flags, not releases."*
