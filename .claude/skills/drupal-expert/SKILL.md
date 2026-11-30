---
name: drupal-expert
description: Drupal 11.4+ development expertise with version-aware fallbacks. Use for modules, themes, routing, PHP namespaces, hooks, services, configuration, testing, and migrations.
---

# Drupal Development Expert

Use Drupal 11.4+ as the default for new custom site work. In an existing project, read its Composer constraints, lockfile, PHP platform and extension metadata before choosing APIs. The lockfile identifies the installed core version. The declared constraints and extension support policy determine the oldest version your changes must run on. Drupal 11.4 requires PHP 8.3 and recommends PHP 8.4. Match the project's PHP floor when choosing language features. [Drupal PHP requirements](https://www.drupal.org/docs/getting-started/system-requirements/php-requirements)

## Research-First Philosophy

Before adding new functionality, check what the project already uses and look for suitable core features, contributed modules, or recipes. Evaluate compatibility and maintenance before adding a dependency.

### How to Research Contrib Modules

Search on [drupal.org/project/project_module](https://www.drupal.org/project/project_module):

**Evaluate module health by checking:**
- Compatibility with the project's supported core versions
- Security coverage (green shield icon)
- Last commit date (active maintenance?)
- Number of sites using it
- Issue queue responsiveness
- Whether it's covered by Drupal's security team

**Ask these questions:**
- Is there a well-maintained contrib module for this?
- Can an existing module be extended rather than building from scratch?
- Is there a Drupal Recipe (10.3+) that bundles this functionality?
- Would a patch to an existing module be better than custom code?

## Core Principles

### 1. Follow Drupal Coding Standards
- Match the namespace and PSR-4 path exactly
- Follow Drupal coding standards and the project's PHPCS ruleset when it uses PHPCS
- Proper docblock comments on all functions and classes
- Use `t()` for all user-facing strings with proper placeholders:
  - `@variable` - sanitized text
  - `%variable` - sanitized and emphasized
  - `:variable` - URL (sanitized)

### 2. Use Dependency Injection

- Inject dependencies into classes through the constructor. Keep controllers, hooks, and plugins focused on their entry points and put shared business logic in services registered in `*.services.yml`.
- Use inherited constructor autowiring in `ControllerBase` and `FormBase` where the subclass supports it. Autowire only when the interface resolves to the right service. Use Symfony's `#[Autowire(service: 'cache.default')]` for an ambiguous service ID or an explicit `create()` factory when adapting constructor arguments.
- Check the specific plugin base and manager. Core's `PluginBase` gained an autowiring factory in 11.3. A plugin can still need `ContainerFactoryPluginInterface` and an explicit factory, especially when it supports older core or its manager uses different construction rules. For a plugin with no dependencies, follow the base class's ordinary constructor.
- Drupal 11.4 also supports autowiring container parameters and `#[Required]` setters through the relevant core traits. Keep constructor injection for required dependencies and consider a setter for inherited classes that would otherwise need to repeat a large constructor. [Controller autowiring](https://www.drupal.org/node/3395716) · [Setter injection](https://www.drupal.org/node/3566688)

### 3. Choose Hooks or Event Subscribers

Use `#[Hook]` on methods in `Drupal\my_module\Hook` for Drupal hook APIs. Module hooks gained OOP support in 11.1, with more hooks converted in 11.2. Theme hooks live in `Drupal\my_theme\Hook` and require 11.3+. Follow the documented signature and confirm discovery and ordering for the hook you are implementing. Keep procedural install and update entry points in the files Drupal expects. Use an event subscriber when the integration exposes a dispatcher event, and follow that dispatcher's event and registration API. [Module hooks](https://www.drupal.org/docs/develop/creating-modules/implementing-hooks-in-drupal-11) · [Theme hooks](https://www.drupal.org/node/3551652)

In a theme, put preprocess hooks in a class such as `src/Hook/PageHooks.php`.

```php
<?php

declare(strict_types=1);

namespace Drupal\my_theme\Hook;

use Drupal\Core\Hook\Attribute\Hook;

/**
 * Prepares theme template variables.
 */
final class PageHooks {

  /**
   * Implements hook_preprocess_html().
   */
  #[Hook('preprocess_html')]
  public function preprocessHtml(array &$variables): void {
    $variables['attributes']['class'][] = 'my-theme';
  }

}
```

### 4. Security First
- Validate input, use parameterized database queries, and enforce route and entity access at the relevant boundaries.
- Use `#plain_text` for plain text, processed text with the intended text format for stored formatted content, and Twig autoescaping for template variables.
- Use Form API or the appropriate CSRF requirement for state-changing routes. Give routes the narrowest permission that fits the operation.

## PHP Namespaces and Discovery

Drupal maps an enabled extension's `Drupal\<machine_name>\` namespace to its `src/` tree. For `my_module.info.yml` the machine name is `my_module`. Each namespace segment and class name must match the path and filename case. Put one autoloadable class per file and use explicit imports for classes and attributes. Use fully qualified names in YAML service and route definitions. Alias imports when two APIs share a short name.

| Role | File relative to the extension | Class namespace |
|---|---|---|
| Controller route | `src/Controller/ExampleController.php` | `Drupal\my_module\Controller` |
| Module hook | `src/Hook/ExampleHooks.php` | `Drupal\my_module\Hook` |
| Theme hook | `src/Hook/ExampleThemeHooks.php` | `Drupal\my_theme\Hook` |
| Block plugin | `src/Plugin/Block/ExampleBlock.php` | `Drupal\my_module\Plugin\Block` |
| Entity bundle class | `src/Entity/Article.php` | `Drupal\my_module\Entity` |
| Service | `src/Service/ExampleService.php` | `Drupal\my_module\Service` |
| Kernel test | `tests/src/Kernel/ExampleTest.php` | `Drupal\Tests\my_module\Kernel` |

Autoloading makes a class available to PHP. Drupal discovery also requires the path, attribute or registration expected by the feature. Check the installed core or contrib plugin manager for its actual plugin subdirectory and attribute class. Register ordinary services or use the project's service registration convention. After moving or renaming a class, update references and verify it through the router, plugin manager, container, or test runner after rebuilding caches.

## Testing and Quality Checks

Prefer automated tests for behavior changes. Extend the nearest existing suite and cover the changed behavior and its meaningful failure cases. For a bug fix, run a regression test against the old behavior where practical, then rerun it after the fix. Start with the smallest test that exercises the real entry point and run the affected suite before handing off.

| Test type | Drupal base class | Use when |
|---|---|---|
| Unit | `UnitTestCase` | Isolated PHP logic and data transformations |
| Kernel | `KernelTestBase` | Services, entities, configuration, hooks, and container integration |
| Functional | `BrowserTestBase` | Full request, permission, and form workflows |
| Functional JavaScript | `WebDriverTestBase` | Behaviors that depend on browser JavaScript or AJAX |

Follow the existing test layout under `tests/src/Unit/`, `Kernel/`, `Functional/`, or `FunctionalJavascript/`. For focused HTTP assertions on Drupal 11.4+, consider `Drupal\Tests\HttpKernelUiHelperTrait` in a kernel test. Use a browser test when the workflow needs a full site or real browser behavior. [Drupal test types](https://www.drupal.org/docs/develop/automated-testing/types-of-tests) · [HTTP kernel test helper](https://www.drupal.org/node/3502609)

### Use the project's toolchain

Find the configured commands in project docs, Composer scripts, DDEV commands, and CI. Use the project's locked development dependencies, rulesets, and test environment. Run each tool only when the project already uses it, including tools configured through CI. Keep existing dependencies, configurations, and baselines intact. If a tool or test service is unavailable, run the checks that are available and record what was skipped. When an automated suite cannot run, verify the changed behavior with a reproducible smoke test where possible.

The commands below are examples for a Composer project with a `web/` docroot. Substitute the actual paths and use the project wrapper, such as `ddev exec`, when CI uses it.

### PHPUnit

Use the project's `phpunit.xml` or `phpunit.xml.dist` and PHPUnit version. Drupal's `drupal/core-dev` supplies compatible test dependencies when the project declares it. Use Drupal core's `core/phpunit.xml.dist` and `core/tests/bootstrap.php` as references for the existing setup. Kernel tests need a dedicated test database (`SIMPLETEST_DB`). Functional tests also need a reachable test site (`SIMPLETEST_BASE_URL`) and a writable browser output directory. JavaScript tests also need the project's WebDriver (`MINK_DRIVER_ARGS_WEBDRIVER`). [Running Drupal PHPUnit tests](https://www.drupal.org/docs/develop/automated-testing/phpunit-in-drupal/running-phpunit-tests)

```bash
vendor/bin/phpunit -c phpunit.xml web/modules/custom/my_module/tests/src/Kernel/MyTest.php
vendor/bin/phpunit -c phpunit.xml web/modules/custom/my_module/tests
```

### PHPCS with Drupal Coder

Use the project's PHPCS ruleset, such as `phpcs.xml` or `phpcs.xml.dist`. When PHPCS and `drupal/coder` are already in use and the project relies on the default Drupal standards, verify `Drupal` and `DrupalPractice` are registered with `vendor/bin/phpcs -i`. Keep any project-specific rules and file exclusions. Apply `phpcbf` only when requested or part of the project's workflow, and scope it to the changed files. [Drupal Coder](https://www.drupal.org/project/coder) · [Drupal.org PHPCS configuration](https://www.drupal.org/docs/develop/git/using-gitlab-to-contribute-to-drupal/using-coder-and-php_codesniffer-in-gitlab-ci)

```bash
# When the project has a PHPCS ruleset.
vendor/bin/phpcs --standard=phpcs.xml web/modules/custom/my_module
# When the project uses the registered Drupal Coder standards directly.
vendor/bin/phpcs --standard=Drupal,DrupalPractice web/modules/custom/my_module
```

### PHPStan

Use the project's `phpstan.neon` or `phpstan.neon.dist`, including any configured `mglaman/phpstan-drupal` and deprecation rules. Honor the project's chosen level and baseline. Prefer level 8 for the affected code when a project already uses PHPStan and leaves the level open. For core development, follow `core/phpstan.neon.dist`. For contrib using Drupal.org's GitLab templates, follow the PHPStan job's active config and core version. [PHPStan in Drupal core](https://www.drupal.org/docs/develop/development-tools/phpstan/phpstan-in-drupal-core) · [PHPStan rule levels](https://phpstan.org/user-guide/rule-levels) · [Drupal.org GitLab templates](https://www.drupal.org/project/gitlab_templates)

```bash
vendor/bin/phpstan analyse -c phpstan.neon web/modules/custom/my_module
# If the project leaves the analysis level open:
vendor/bin/phpstan analyse -c phpstan.neon --level=8 web/modules/custom/my_module
```

### Rector

When Rector is configured, use the project's `rector.php` and its `palantirnet/drupal-rector` rules for the target Drupal version if configured. Start with a dry run scoped to the affected custom code. Review proposed changes and rerun the affected tests after applying any changes. [Drupal Rector](https://github.com/palantirnet/drupal-rector)

```bash
vendor/bin/rector process --config rector.php --dry-run web/modules/custom/my_module
```

## Module Structure

```
my_module/
├── my_module.info.yml
├── my_module.services.yml     # Service definitions
├── my_module.routing.yml      # Form and compatibility routes, when needed
├── my_module.permissions.yml  # Permissions
├── my_module.libraries.yml    # CSS/JS libraries
├── config/
│   ├── install/               # Default config
│   ├── optional/              # Optional config (dependencies)
│   └── schema/                # Config schema (REQUIRED for custom config)
├── src/
│   ├── Controller/            # Attributed routes on Drupal 11.4+
│   ├── Form/
│   ├── Plugin/
│   │   ├── Block/
│   │   └── Field/
│   ├── Service/
│   ├── EventSubscriber/
│   └── Hook/                  # Object-oriented hook implementations
├── templates/                 # Twig templates
└── tests/
    └── src/
        ├── Unit/
        ├── Kernel/
        └── Functional/
```

## Common Patterns

### Service Definition
```yaml
services:
  my_module.my_service:
    class: Drupal\my_module\Service\MyService
    arguments: ['@entity_type.manager', '@current_user', '@logger.factory']
```

### Controller Routes

For a new controller route on Drupal 11.4+, use `Symfony\Component\Routing\Attribute\Route` on the action in the module's `Controller` namespace. Use a module-prefixed name and a least-privilege permission declared in `my_module.permissions.yml`. Import the Symfony routing **attribute**, and wrap static titles in `TranslatableMarkup`.

```php
<?php

declare(strict_types=1);

namespace Drupal\my_module\Controller;

use Drupal\Core\Controller\ControllerBase;
use Drupal\Core\StringTranslation\TranslatableMarkup;
use Symfony\Component\Routing\Attribute\Route;

/**
 * Displays the module's example page.
 */
final class ExampleController extends ControllerBase {

  /**
   * Builds the example page.
   *
   * @return array<string, mixed>
   *   A render array for the example page.
   */
  #[Route(
    path: '/my-module/example',
    name: 'my_module.example',
    requirements: ['_permission' => 'access my_module example'],
    defaults: ['_title' => new TranslatableMarkup('Example page')],
    methods: ['GET'],
  )]
  public function page(): array {
    return ['#markup' => $this->t('Welcome to the example page.')];
  }

}
```

Keep `*.routing.yml` for form routes using `_form` and for controller routes that must also work below 11.4. Use the entity route provider or route subscriber when generating or altering routes through those APIs. When converting YAML, preserve the route name, path, requirements, options, methods, and parameter conversion. Define each route in one place. Rebuild caches and verify that a permitted user can reach it and a user without the permission receives a denial. [Route attribute change record](https://www.drupal.org/node/3324758)

### Plugin (Block Example)

Put this plugin in `src/Plugin/Block/MyBlock.php`.

```php
<?php

declare(strict_types=1);

namespace Drupal\my_module\Plugin\Block;

use Drupal\Core\Block\Attribute\Block;
use Drupal\Core\Block\BlockBase;
use Drupal\Core\StringTranslation\TranslatableMarkup;

/**
 * Displays a short example message.
 */
#[Block(id: 'my_block', admin_label: new TranslatableMarkup('My block'))]
final class MyBlock extends BlockBase {

  /**
   * {@inheritdoc}
   */
  public function build(): array {
    return ['#markup' => $this->t('Example block')];
  }

}
```

### Configuration Schema

Define typed schema for custom configuration. For simple settings forms, use `ConfigFormBase` with `#config_target` and schema constraints. Call `parent::buildForm()` to wire default values, validation, and saving. Put fresh-install defaults in `config/install/`. [Simple configuration form change record](https://www.drupal.org/node/3373502)
```yaml
# config/schema/my_module.schema.yml
my_module.settings:
  type: config_object
  label: 'My Module settings'
  mapping:
    enabled:
      type: boolean
      label: 'Enabled'
    limit:
      type: integer
      label: 'Limit'
      constraints:
        Range:
          min: 1
          max: 100
```

### Entity Bundle Classes

On Drupal 11.4+, import `Drupal\Core\Entity\Attribute\Bundle` and use it on a class under the module's `Entity` namespace when you need bundle-specific logic. For example, a class extending `Drupal\node\Entity\Node` can use `#[Bundle(entityType: 'node', bundle: 'article')]`. Declare the extension dependency, and provide the `article` node type through configuration or a recipe if the project needs it. A node bundle class is discovered only for an existing node type. Use the bundle info hook on older supported versions and coordinate ownership if several modules modify the same bundle. [Bundle attribute change record](https://www.drupal.org/node/3574891)

## Install, Updates, and One-Time Cutovers

Compare the PR with its base and check where the feature has run before adding an update hook.

- For an unmerged PR confined to disposable environments, fold revisions into the `hook_install()`, `hook_schema()`, default config, or update hooks already introduced in that PR. Recreate a disposable install or restore a pre-feature snapshot to retest it.
- Start the upgrade path from the state of a supported deployed site. `config/install/` applies when the module is installed. Use the project's config deployment for managed site config, `hook_update_N()` for required schema changes, and `hook_post_update_NAME()` when a required data change needs a fully bootstrapped Drupal. Preserve the names, numbers, and behavior of updates that shipped or may have run on a site that must be retained. Add a follow-up update when those sites need another transition. [Drupal configuration management](https://www.drupal.org/docs/administering-a-drupal-site/configuration-management/managing-your-sites-configuration) · [Drupal Update API](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Extension%21module.api.php/group/update_api/11.x)
- Check that a fresh install reaches the intended state. When an upgrade is required, prefer an automated test with `UpdatePathTestBase` against a fixture representing the deployed starting state. [Writing Drupal update tests](https://www.drupal.org/docs/drupal-apis/update-api/writing-automated-update-tests)

For a one-off feature backfill or cutover tied to a specific site or dataset, prefer a version-controlled script in the project's scripts directory. Run it explicitly through the project's CLI. For sites using Drush, `php:script` can bootstrap Drupal for the script. Keep the module's update path for transitions that every supported installation needs. [Drush script command](https://www.drush.org/13.x/commands/php_script/)

Include a short runbook with the target environment and records, prerequisites, command and deploy order, success checks, and retry or recovery steps. Test against a representative copy before cutover. Where practical, make the script safe to rerun after a partial failure and report the records it changed.

## Database Queries

Always use the database abstraction layer:

```php
// CORRECT - parameterized query
$query = $this->database->select('node', 'n');
$query->fields('n', ['nid', 'title']);
$query->condition('n.type', $type);
$query->range(0, 10);
$results = $query->execute();

// NEVER do this - SQL injection risk
$result = $this->database->query("SELECT * FROM node WHERE type = '$type'");
```

## Cache Metadata

Attach cacheability that reflects the data and conditions the output depends on. Tags express invalidation, contexts express variation, and max-age expresses time limits. Prefer deriving metadata from entities, config objects, and access results rather than copying example tags or adding fixed expiry times.

```php
use Drupal\Core\Cache\CacheableMetadata;

$access = $node->access('view', $account, TRUE);
$build = ['#plain_text' => $access->isAllowed() ? $node->label() : ''];
CacheableMetadata::createFromObject($node)
  ->addCacheableDependency($access)
  ->applyTo($build);
```

Preserve the cacheability of denied and neutral access results as well. Return a cacheable `AccessResultInterface` from custom route access callbacks. Where practical, test the second request with a warmed cache and a different permission or entity access outcome.

### Cache Tag Conventions
- `node:123` - specific node
- `node_list` - any node list
- `user:456` - specific user
- `config:my_module.settings` - configuration

## CLI-First Development Workflows

**Before writing custom code, use Drush generators to scaffold boilerplate code.**

Drush's code generation features follow Drupal best practices and coding standards, reducing errors and accelerating development. Always prefer CLI tools over manual file creation for standard Drupal structures.

### Content Types and Fields

**CRITICAL: Use CLI commands to create content types and fields instead of manual configuration or PHP code.**

#### Create Content Types

```bash
# Interactive mode - Drush prompts for all details
drush generate content-entity

# Create via PHP eval (for scripts/automation)
drush php:eval "
\$type = \Drupal\node\Entity\NodeType::create([
  'type' => 'article',
  'name' => 'Article',
  'description' => 'Articles with images and tags',
  'new_revision' => TRUE,
  'display_submitted' => TRUE,
  'preview_mode' => 1,
]);
\$type->save();
echo 'Content type created.';
"
```

#### Create Fields

```bash
# Interactive mode (recommended for first-time use)
drush field:create

# Non-interactive mode with all parameters
drush field:create node article \
  --field-name=field_subtitle \
  --field-label="Subtitle" \
  --field-type=string \
  --field-widget=string_textfield \
  --is-required=0 \
  --cardinality=1

# Create a reference field
drush field:create node article \
  --field-name=field_tags \
  --field-label="Tags" \
  --field-type=entity_reference \
  --field-widget=entity_reference_autocomplete \
  --cardinality=-1 \
  --target-type=taxonomy_term

# Create an image field
drush field:create node article \
  --field-name=field_image \
  --field-label="Image" \
  --field-type=image \
  --field-widget=image_image \
  --is-required=0 \
  --cardinality=1
```

**Common field types:**
- `string` - Plain text
- `string_long` - Long text (textarea)
- `text_long` - Formatted text
- `text_with_summary` - Body field with summary
- `integer` - Whole numbers
- `decimal` - Decimal numbers
- `boolean` - Checkbox
- `datetime` - Date/time
- `email` - Email address
- `link` - URL
- `image` - Image upload
- `file` - File upload
- `entity_reference` - Reference to other entities
- `list_string` - Select list
- `telephone` - Phone number

**Common field widgets:**
- `string_textfield` - Single line text
- `string_textarea` - Multi-line text
- `text_textarea` - Formatted text area
- `text_textarea_with_summary` - Body with summary
- `number` - Number input
- `checkbox` - Single checkbox
- `options_select` - Select dropdown
- `options_buttons` - Radio buttons/checkboxes
- `datetime_default` - Date picker
- `email_default` - Email input
- `link_default` - URL input
- `image_image` - Image upload
- `file_generic` - File upload
- `entity_reference_autocomplete` - Autocomplete reference

#### Manage Fields

```bash
# List all fields on a content type
drush field:info node article

# List available field types
drush field:types

# List available field widgets
drush field:widgets

# List available field formatters
drush field:formatters

# Delete a field
drush field:delete node.article.field_subtitle
```

### Generate Module Scaffolding

```bash
# Generate a complete module
drush generate module
# Prompts for: module name, description, package, dependencies

# Generate a controller
drush generate controller
# Prompts for: module, class name, route path, services to inject

# Generate a simple form
drush generate form-simple
# Creates form with submit/validation, route, and menu link

# Generate a config form
drush generate form-config
# Creates settings form with automatic config storage

# Generate a block plugin
drush generate plugin:block
# Creates block plugin with dependency injection support

# Generate a service
drush generate service
# Creates service class and services.yml entry

# Generate a hook implementation
drush generate hook
# Review discovery and support for the installed Drupal version.

# Generate an event subscriber
drush generate event-subscriber
# Creates subscriber class and services.yml entry
```

### Generate Entity Types

```bash
# Generate a custom content entity
drush generate entity:content
# Creates entity class, storage, access control, views integration

# Generate a config entity
drush generate entity:configuration
# Creates config entity with list builder and forms
```

### Generate Common Patterns

```bash
# Generate a plugin (various types)
drush generate plugin:field:formatter
drush generate plugin:field:widget
drush generate plugin:field:type
drush generate plugin:block
drush generate plugin:condition
drush generate plugin:filter

# Generate a Drush command
drush generate drush:command-file

# Generate a test
drush generate test:unit
drush generate test:kernel
drush generate test:browser
```

### Create Test Content

**Use Devel Generate for test data instead of manual entry:**

```bash
# Generate 50 nodes
drush devel-generate:content 50 --bundles=article,page --kill

# Generate taxonomy terms
drush devel-generate:terms 100 tags --kill

# Generate users
drush devel-generate:users 20

# Generate media entities
drush devel-generate:media 30 --bundles=image,document
```

### Workflow Best Practices

**1. Always start with generators:**
```bash
# Create module structure first
drush generate module

# Then generate specific components
drush generate controller
drush generate form-config
drush generate service
```

**2. Use field:create for all field additions:**
```bash
# Never manually create field config files
# Use drush field:create instead
drush field:create node article --field-name=field_subtitle
```

**3. Export configuration after CLI changes:**
```bash
# After creating fields/content types via CLI
drush config:export -y
```

**4. Document your scaffolding in README:**
```markdown
## Regenerating Module Structure

This module was scaffolded with:
- drush generate module
- drush generate controller
- drush field:create node article --field-name=field_custom
```

### Avoiding Common Mistakes

**DON'T manually create:**
- Content type config files (`node.type.*.yml`)
- Field config files (`field.field.*.yml`, `field.storage.*.yml`)
- View mode config (`core.entity_view_display.*.yml`)
- Form mode config (`core.entity_form_display.*.yml`)

**DO use CLI commands:**
- `drush generate` for code scaffolding
- `drush field:create` for fields
- `drush php:eval` for content types
- `drush config:export` to capture changes

### Integration with DDEV/Docker

```bash
# When using DDEV
ddev drush generate module
ddev drush field:create node article

# When using Docker Compose
docker compose exec php drush generate module
docker compose exec php drush field:create node article

# When using DDEV with custom commands
ddev exec drush generate controller
```

### Non-Interactive Mode for Automation and AI Agents

**CRITICAL: Drush generators are interactive by default. Use these techniques to bypass prompts for automation, CI/CD pipelines, and AI-assisted development.**

#### Method 1: `--answers` with JSON (Recommended)

Pass all answers as a JSON object. This is the most reliable method for complete automation:

```bash
# Generate a complete module non-interactively
drush generate module --answers='{
  "name": "My Custom Module",
  "machine_name": "my_custom_module",
  "description": "A custom module for specific functionality",
  "package": "Custom",
  "dependencies": "",
  "install_file": "no",
  "libraries": "no",
  "permissions": "no",
  "event_subscriber": "no",
  "block_plugin": "no",
  "controller": "no",
  "settings_form": "no"
}'

# Generate a controller non-interactively
drush generate controller --answers='{
  "module": "my_custom_module",
  "class": "MyController",
  "services": ["entity_type.manager", "current_user"]
}'

# Generate a form non-interactively
drush generate form-simple --answers='{
  "module": "my_custom_module",
  "class": "ContactForm",
  "form_id": "my_custom_module_contact",
  "route": "yes",
  "route_path": "/contact-us",
  "route_title": "Contact Us",
  "route_permission": "access content",
  "link": "no"
}'
```

#### Method 2: Sequential `--answer` Flags

For simpler generators, use multiple `--answer` (or `-a`) flags in order:

```bash
# Answers are consumed in order of the prompts
drush generate controller --answer="my_module" --answer="PageController" --answer=""

# Short form
drush gen controller -a my_module -a PageController -a ""
```

#### Method 3: Discover Required Answers

Use `--dry-run` with verbose output to discover all prompts and their expected values:

```bash
# Preview generation and see all prompts
drush generate module -vvv --dry-run

# This shows you exactly what answers are needed
# Then re-run with --answers JSON
```

#### Method 4: Auto-Accept Defaults

Use `-y` or `--yes` to accept all default values (useful when defaults are acceptable):

```bash
# Accept all defaults
drush generate module -y

# Combine with some answers to override specific defaults
drush generate module --answer="My Module" -y
```

#### Complete Non-Interactive Examples

**Generate a block plugin:**
```bash
drush generate plugin:block --answers='{
  "module": "my_custom_module",
  "plugin_id": "my_custom_block",
  "admin_label": "My Custom Block",
  "category": "Custom",
  "class": "MyCustomBlock",
  "services": ["entity_type.manager"],
  "configurable": "no",
  "access": "no"
}'
```

**Generate a service:**
```bash
drush generate service --answers='{
  "module": "my_custom_module",
  "service_name": "my_custom_module.helper",
  "class": "HelperService",
  "services": ["database", "logger.factory"]
}'
```

**Generate an event subscriber:**
```bash
drush generate event-subscriber --answers='{
  "module": "my_custom_module",
  "class": "MyEventSubscriber",
  "event": "kernel.request"
}'
```

**Generate a Drush command:**
```bash
drush generate drush:command-file --answers='{
  "module": "my_custom_module",
  "class": "MyCommands",
  "services": ["entity_type.manager"]
}'
```

#### Common Answer Keys Reference

| Generator | Common Answer Keys |
|-----------|-------------------|
| `module` | `name`, `machine_name`, `description`, `package`, `dependencies`, `install_file`, `libraries`, `permissions`, `event_subscriber`, `block_plugin`, `controller`, `settings_form` |
| `controller` | `module`, `class`, `services` |
| `form-simple` | `module`, `class`, `form_id`, `route`, `route_path`, `route_title`, `route_permission`, `link` |
| `form-config` | `module`, `class`, `form_id`, `route`, `route_path`, `route_title` |
| `plugin:block` | `module`, `plugin_id`, `admin_label`, `category`, `class`, `services`, `configurable`, `access` |
| `service` | `module`, `service_name`, `class`, `services` |
| `event-subscriber` | `module`, `class`, `event` |

#### Best Practices for AI-Assisted Development

1. **Always use `--answers` JSON** - Most reliable for deterministic generation
2. **Validate with `--dry-run` first** - Preview output before writing files
3. **Escape quotes properly** - Use single quotes around JSON, double quotes inside
4. **Chain with config export** - Always export config after field creation:
   ```bash
   drush field:create node article --field-name=field_subtitle && drush cex -y
   ```
5. **Document your commands** - Store generation commands in project README for reproducibility

#### Troubleshooting

**"Missing required answer" error:**
```bash
# Use -vvv to see which answer is missing
drush generate module -vvv --answers='{"name": "Test"}'
```

**JSON parsing errors:**
```bash
# Ensure proper escaping - use single quotes outside, double inside
drush generate module --answers='{"name": "Test Module"}'  # Correct
drush generate module --answers="{"name": "Test Module"}"  # Wrong - shell interprets braces
```

**Interactive prompt still appears:**
```bash
# Some prompts may not have defaults - provide all required answers
# Use --dry-run first to identify all prompts
drush generate module -vvv --dry-run 2>&1 | grep -E "^\s*\?"
```

## Essential Drush Commands

```bash
drush cr                    # Clear cache
drush cex -y                # Export config
drush cim -y                # Import config
drush updb -y               # Run updates
drush en module_name        # Enable module
drush pmu module_name       # Uninstall module
drush ws --severity=error   # Watch logs
drush php:eval "code"       # Run PHP

# Code generation (see CLI-First Development above)
drush generate              # List all generators
drush gen module            # Generate module (gen is alias)
drush field:create          # Create field (fc is alias)
drush entity:create         # Create entity content
```

Drupal 11.4 introduced the experimental `vendor/bin/dr` CLI. Use `vendor/bin/dr list` to check the installed commands and keep the project's existing Drush workflow for routine development. For an opt-in core CLI command, put a class under `Drupal\my_module\Command` in `src/Command/` and import `Symfony\Component\Console\Attribute\AsCommand`. Use a command name such as `my-module:greet`. Check the core CLI API for the target version before relying on it for automation. [Core CLI change record](https://www.drupal.org/node/3584928)

## Translation

**Every user-facing string must go through Drupal's translation API. Never output raw strings.**

| Context | Correct |
|---------|---------|
| PHP (service/controller/form) | `$this->t('Hello @name', ['@name' => $name])` |
| PHP (static context) | `t('Hello @name', ['@name' => $name])` |
| Plugin attribute | `new TranslatableMarkup('My Block')` |
| Twig | `{% trans %}Hello {{ name }}{% endtrans %}` |

### Placeholder types
- `@variable` — escaped text
- `%variable` — escaped and emphasised (wrapped in `<em>`)
- `:variable` — URL (escaped)

### Injecting the translation service
```php
public function __construct(
  protected TranslationInterface $translation,
) {}

// Then use:
$this->translation->translate('Some string');
// Or the shorthand via StringTranslationTrait:
$this->t('Some string');
```

Add `use StringTranslationTrait;` to classes that need `$this->t()` without full DI.

### What NOT to do
```php
// Wrong — raw string
return ['#markup' => 'Submit form'];

// Wrong — hardcoded non-English
return ['#markup' => 'Indsend formular'];

// Correct
return ['#markup' => $this->t('Submit form')];
```

## Twig Best Practices

- Rely on autoescaping for text variables. Pass render arrays and Drupal attributes through Twig so rendering and cacheability are preserved.
- Use `{% trans %}` for translatable strings and libraries for CSS and JavaScript. Consider Single-Directory Components for reusable UI.
- Drupal 11.4 adds Twig's `html_attr()`, `html_classes()`, and `html_cva()` helpers. Check the site's core version before using them in shared themes. [Drupal 11.4 release notes](https://www.drupal.org/project/drupal/releases/11.4.0)
- Enable Twig debugging and use `{{ dump(variable) }}` in development.

```twig
{# Correct - uses translation #}
{% trans %}Hello {{ name }}{% endtrans %}

{# Attach library #}
{{ attach_library('my_module/my-library') }}

{# Render Drupal's structured content. #}
{{ content }}
```

## Before You Code Checklist

1. [ ] Searched drupal.org for existing modules?
2. [ ] Checked if a Recipe exists (Drupal 10.3+)?
3. [ ] Reviewed similar contrib modules for patterns?
4. [ ] Confirmed no suitable solution exists?
5. [ ] Planned test coverage?
6. [ ] Defined config schema for any custom config?
7. [ ] Using dependency injection (no static calls)?

## Supporting Older Core Versions

| Feature | Modern floor | Compatibility approach |
|---|---|---|
| Controller route and entity bundle attributes | 11.4 | Use YAML controller routes and the bundle info hook. |
| Theme OOP hooks | 11.3 | Use procedural theme hooks where needed and verify any `#[LegacyHook]` bridge on both versions. |
| Module OOP hooks | 11.1, with expanded support in 11.2 | Use procedural hooks or a tested `#[LegacyHook]` bridge for the particular hook. |
| Plugin attributes and autowiring | Depends on the plugin manager and base class | Check the plugin type's discovery and construction APIs on the minimum supported core. |

Test the advertised range, including the oldest supported minor. Confirm that any compatibility hook runs once. [Drupal 11.2 hook changes](https://www.drupal.org/blog/drupal-11-2-0)

### Deprecated APIs to Avoid

```php
// DEPRECATED - don't use
drupal_set_message()           // Use messenger service
format_date()                  // Use date.formatter service
entity_load()                  // Use entity_type.manager
db_select()                    // Use database service
drupal_render()                // Use renderer service
\Drupal::l()                   // Use Link::fromTextAndUrl()
```

### Check Deprecations

Use the project's existing PHPStan deprecation rules, Drupal Rector dry run, or upgrade checks against the target Drupal version. Review change records and exercise the affected code with the site's tests.

### info.yml Compatibility

```yaml
# Default for a new module using Drupal 11.4 APIs.
core_version_requirement: ^11.4
```

Use the actual minimum version for shared extensions, and keep the constraint accurate when adding a version-specific API.

### Recipes (D10.3+)

Use recipes for reusable site configuration and modules for custom runtime features. Confirm the selected recipe provides the content types and config you expect.

```bash
# Run from the Composer project root. The recipe path is relative to the webroot.
vendor/bin/dr recipe:apply core/recipes/standard

# On older core, run the legacy command from the webroot.
php core/scripts/drupal recipe core/recipes/standard
```

### Testing Compatibility

Run tests on the lowest supported core minor and the latest stable supported core. Check deprecations against the version the site will upgrade to.

### Migration Planning

Before upgrading D10 → D11:
1. Run the project's configured deprecation checks
2. Update all contrib modules to D11-compatible versions
3. Convert annotations to attributes
4. Consider moving hooks to OOP style
5. Test thoroughly in staging environment

## AI-Assisted Development Patterns

**This section describes methodologies for effective AI-assisted Drupal development, based on patterns from the Drupal community's AI tooling.**

### The Context-First Approach

**CRITICAL: Always gather context before generating code.** AI produces significantly better output when it understands your project's existing patterns.

#### Step 1: Find Similar Files

Before generating new code, locate similar implementations in your codebase:

```bash
# Find similar services
find modules/custom -name "*.services.yml" -exec grep -l "entity_type.manager" {} \;

# Find similar forms
find modules/custom -name "*Form.php" -type f

# Find similar controllers
find modules/custom -path "*/Controller/*.php" -type f

# Find similar plugins
find modules/custom -path "*/Plugin/Block/*.php" -type f
```

**Why this matters:** When you show existing code patterns to AI, it will:
- Match your naming conventions
- Use the same dependency injection patterns
- Follow your project's architectural style
- Integrate consistently with existing code

#### Step 2: Understand Project Patterns

Before requesting code generation, identify:

```markdown
1. **Naming patterns**
   - Service naming: `my_module.helper` vs `my_module_helper`
   - Class naming: `MyModuleHelper` vs `HelperService`
   - File organization: flat vs nested directories

2. **Dependency patterns**
   - Which services are commonly injected?
   - How is logging handled?
   - How are entities loaded?

3. **Configuration patterns**
   - Where is config stored?
   - How are settings forms structured?
   - What schema patterns are used?
```

#### Step 3: Provide Context in Requests

Structure your requests with explicit context:

```markdown
**Bad request:**
"Create a service that processes nodes"

**Good request:**
"Create a service that processes article nodes.

Context:
- See existing service pattern in modules/custom/my_module/src/ArticleManager.php
- Inject entity_type.manager and logger.factory (like other services in this module)
- Follow the naming pattern: my_module.article_processor
- Add config schema following modules/custom/my_module/config/schema/*.yml pattern"
```

### Structured Prompting for Drupal Tasks

**Use hierarchical prompts for complex generation tasks.** This approach, documented by Jacob Rockowitz, produces consistently better results.

#### Prompt Template Structure

```markdown
## Task
[One sentence describing what you want to create]

## Module Context
- Module name: my_custom_module
- Module path: modules/custom/my_custom_module
- Drupal version: 11.4+
- PHP version: 8.3 minimum, 8.4 recommended

## Requirements
- [Specific requirement 1]
- [Specific requirement 2]
- [Specific requirement 3]

## Code Standards
- Use constructor property promotion
- Use PHP 8 attributes for plugins
- Inject all dependencies (no \Drupal::service())
- Include proper docblocks
- Follow Drupal coding standards

## Similar Files (for reference)
- [Path to similar implementation]
- [Path to similar implementation]

## Expected Output
- [File 1]: [Description]
- [File 2]: [Description]
```

#### Example: Creating a Block Plugin

```markdown
## Task
Create a block that displays recent articles with a configurable limit.

## Module Context
- Module name: my_articles
- Module path: modules/custom/my_articles
- Drupal version: 11.4+
- PHP version: 8.3 minimum, 8.4 recommended

## Requirements
- Display recent article nodes (type: article)
- Configurable number of items (default: 5)
- Show title, date, and teaser
- Cache per page with article list tag
- Access: view published content permission

## Code Standards
- Use #[Block] attribute (not annotation)
- Inject entity_type.manager and date.formatter
- Check whether the plugin base supports autowiring or needs an explicit factory
- Include config schema

## Similar Files
- modules/custom/my_articles/src/Plugin/Block/FeaturedArticleBlock.php

## Expected Output
- src/Plugin/Block/RecentArticlesBlock.php
- config/schema/my_articles.schema.yml (update)
```

### The Inside-Out Approach

**Based on the Drupal AI CodeGenerator pattern**, this methodology breaks complex tasks into deterministic steps:

#### Phase 1: Task Classification

Determine what type of task is being requested:

| Type | Description | Approach |
|------|-------------|----------|
| **Create** | New file/component needed | Generate with DCG, then customize |
| **Edit** | Modify existing code | Read first, then targeted changes |
| **Information** | Question about code/architecture | Search and explain |
| **Composite** | Multiple steps needed | Break down, execute sequentially |

#### Phase 2: Solvability Check

Before generating, verify:

```markdown
✓ Required dependencies available?
✓ Target directory exists and is writable?
✓ No conflicting files/classes?
✓ All referenced services/classes exist?
✓ Compatible with Drupal version?
```

#### Phase 3: Scaffolding First

**Use DCG to scaffold, then customize.** This ensures Drupal best practices:

```bash
# 1. Generate base structure
drush generate plugin:block --answers='{
  "module": "my_module",
  "plugin_id": "recent_articles",
  "admin_label": "Recent Articles",
  "class": "RecentArticlesBlock"
}'

# 2. Review generated code
cat modules/custom/my_module/src/Plugin/Block/RecentArticlesBlock.php

# 3. Customize with specific requirements
# (AI edits the generated file to add business logic)
```

#### Phase 4: Verify Behavior

Add or extend tests for changed behavior in the project's existing suite. Use the matching test base class and run the tests with the project's configured runner.

### Iterative Development Workflow

**Expect 80% completion from AI-generated code.** Plan for refinement cycles.

#### The Realistic Workflow

```
┌─────────────────────────────────────────────────────────────┐
│  1. GATHER CONTEXT                                          │
│     - Find similar files                                    │
│     - Understand patterns                                   │
│     - Document requirements                                 │
├─────────────────────────────────────────────────────────────┤
│  2. GENERATE (AI does ~80%)                                 │
│     - Use structured prompt                                 │
│     - Scaffold with DCG                                     │
│     - Generate business logic                               │
├─────────────────────────────────────────────────────────────┤
│  3. REVIEW & REFINE (Human does ~20%)                       │
│     - Check security (XSS, SQL injection, access)           │
│     - Verify DI compliance                                  │
│     - Validate config schema                                │
│     - Run the configured quality checks                              │
├─────────────────────────────────────────────────────────────┤
│  4. TEST                                                    │
│     - Run generated tests                                   │
│     - Add edge case tests                                   │
│     - Manual smoke testing                                  │
├─────────────────────────────────────────────────────────────┤
│  5. ITERATE (if needed)                                     │
│     - Fix failing tests                                     │
│     - Address review feedback                               │
│     - Refine based on testing                               │
└─────────────────────────────────────────────────────────────┘
```

#### Common Refinement Tasks

| Issue | Solution |
|-------|----------|
| PHPCS errors | Fix changed files against the project ruleset |
| Missing DI | Add to constructor, update `create()` method |
| No cache metadata | Add `#cache` with tags, contexts, max-age |
| Missing access check | Add permission check or access handler |
| No config schema | Create schema file matching config structure |
| Hardcoded strings | Wrap in `$this->t()` with proper placeholders |

### Integration with Drupal AI Module

**When the AI module is available**, leverage `drush aigen` for rapid prototyping:

```bash
# Check if AI Generation is available
drush pm:list --filter=ai_generation

# Generate a complete content type
drush aigen "Create a content type called 'Event' with fields: title, date (datetime), location (text), description (formatted text), image (media reference)"

# Generate a view
drush aigen "Create a view showing upcoming events sorted by date with a calendar display"

# Generate a custom module
drush aigen "Create a module that sends email notifications when new events are created"
```

**Important:** Always review AI-generated code. The AI Generation module is experimental and intended for development only.

### Prompt Patterns for Common Tasks

#### Content Type with Fields

```markdown
Create a content type for [purpose].

Content type:
- Machine name: [machine_name]
- Label: [Human Label]
- Description: [Description]
- Publishing options: published by default, create new revision
- Display author and date: no

Fields:
1. [field_name] ([field_type]): [description] - [required/optional]
2. [field_name] ([field_type]): [description] - [required/optional]

After creation, export config with: drush cex -y
```

#### Custom Service

```markdown
Create a service for [purpose].

Service:
- Name: [module].service_name
- Class: Drupal\[module]\[ServiceClass]
- Inject: [service1], [service2]

Methods:
- methodName(params): return_type - [description]
- methodName(params): return_type - [description]

Include:
- Interface definition
- services.yml entry
- PHPDoc with @param and @return
```

#### Event Subscriber

```markdown
Create an event subscriber for [purpose].

Subscriber:
- Class: Drupal\[module]\EventSubscriber\[ClassName]
- Event: [event.name]
- Priority: [0-100]

Behavior:
- [Describe what should happen when event fires]

Include:
- services.yml entry with tags
- Proper type hints
```

### Debugging AI-Generated Code

When generated code doesn't work:

```bash
# 1. Check for PHP syntax errors
php -l modules/custom/my_module/src/MyClass.php

# 2. Clear all caches
drush cr

# 3. Check service container
drush devel:services | grep my_module

# 4. Check for missing use statements
grep -n "^use" modules/custom/my_module/src/MyClass.php

# 5. Verify class is autoloaded
drush php:eval "class_exists('Drupal\my_module\MyClass') ? print 'Found' : print 'Not found';"

# 6. Check logs
drush ws --severity=error --count=20
```

## Sources

- [Drupal Testing Types](https://www.drupal.org/docs/develop/automated-testing/types-of-tests)
- [Services and Dependency Injection](https://www.drupal.org/docs/drupal-apis/services-and-dependency-injection)
- [Drupal 11.4 release overview](https://www.drupal.org/blog/drupal-11-4-0)
- [PHPUnit in Drupal](https://www.drupal.org/docs/develop/automated-testing/phpunit-in-drupal)
- [Drupal 11 Readiness](https://www.drupal.org/docs/upgrading-drupal/how-to-prepare-your-drupal-7-or-8-site-for-drupal-9/deprecation-checking-and-correction-tools)
- [OOP Hooks](https://www.drupal.org/docs/develop/creating-modules/implementing-hooks-in-drupal-11)
- [Drupal Recipes](https://www.drupal.org/docs/extending-drupal/drupal-recipes)
- [Drush Code Generators](https://drupalize.me/tutorial/develop-drupal-modules-faster-drush-code-generators)
- [Drush Generate Command](https://www.drush.org/13.x/commands/generate/)
- [Drush field:create](https://www.drush.org/13.x/commands/field_create/)
- [Scaffold Custom Content Entity with Drush](https://drupalize.me/tutorial/scaffold-custom-content-entity-type-drush-generators)
- [Drupal Code Generator (DCG)](https://github.com/Chi-teck/drupal-code-generator)
- [Building a Drupal Module Using AI - Jacob Rockowitz](https://www.jrockowitz.com/blog/building-a-drupal-model-using-al)
- [AI Generation Module](https://www.drupal.org/project/ai_generation)
- [AI Module](https://www.drupal.org/project/ai)
- [CodeGenerator Agent Pattern](https://git.drupalcode.org/-/snippets/261)
