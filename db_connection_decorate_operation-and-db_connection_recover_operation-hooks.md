## How are hooks called

The hooks are defined in the [ConnectionHookSpec class](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-core/src/vdk/api/plugin/connection_hook_spec.py)
and used via the [ConnectionHookSpecFactory class](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-core/src/vdk/internal/builtin_plugins/connection/connection_hooks.py#L36). The factory is used in the [ManagedCursor class](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-core/src/vdk/internal/builtin_plugins/connection/managed_cursor.py#L43).

## Known problems

## Proposed solutions