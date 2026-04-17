# PhpStorm MCP Tools

When PhpStorm is running with MCP, prefer these tools over CLI for faster, indexed results.

| CLI Command | PhpStorm MCP Equivalent |
|-------------|------------------------|
| `symfony console debug:router` | `mcp__phpstorm__list_symfony_routes_controllers` |
| `symfony console debug:container` / `debug:autowiring` | `mcp__phpstorm__locate_symfony_service` |
| Grep for class/method definitions | `mcp__phpstorm__get_symbol_info` |
| Reading entity mapping files | `mcp__phpstorm__list_doctrine_entities` + `list_doctrine_entity_fields` |
| `vendor/bin/phpstan analyse` (single file) | `mcp__phpstorm__get_inspections` (includes quick fixes) |
| Cross-project rename via Edit + Grep | `mcp__phpstorm__rename_refactoring` |

If these tools are not in your tool list, use the CLI commands. Do not warn about their absence.