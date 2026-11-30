---
name: module-scaffold
description: Generate a Drupal module using Drupal 11.4 defaults and the project's compatibility requirements
arguments: "[module_name]"
---

# Scaffold a Drupal module

Use `/module-scaffold [module_name]`. Check the project for existing code and suitable core or contributed extensions. Read `composer.json`, `composer.lock`, and existing custom modules to find the webroot, supported core and PHP versions, and naming conventions. Default new work to Drupal 11.4+ when no other compatibility target is specified.

Use the supplied module machine name if it starts with a lowercase letter and contains only lowercase letters, digits, and underscores. Check that it is available. Ask for missing requirements that affect what the module needs.

## Module metadata and classes

Create `my_module.info.yml` and add extension dependencies as needed. Set the core requirement to the oldest supported version. This example uses 11.4 APIs.

```yaml
name: 'My Module'
type: module
description: 'Provides the project-specific feature.'
core_version_requirement: ^11.4
package: Custom
```

Use the machine name in `Drupal\my_module` and match namespace segments and class names to their case-sensitive paths under `src/`. Use `Drupal\Tests\my_module` for tests in `tests/src/`. When adding hooks, use the applicable `#[Hook]` methods in `src/Hook/`. Add procedural entry-point files when required for install or update hooks, or to support an older core version.

For a feature still in an unmerged PR, revise the install logic, default config, or update functions introduced by that PR when only disposable sites have run them. Add a separate update when the supported deployed state needs a transition the existing path cannot cover. For a site-specific backfill or cutover, prefer a standalone script and a short runbook.

## Controller page

Put this example in `src/Controller/ExampleController.php`. `ControllerBase` can autowire `ConfigFactoryInterface`. Declare `access my_module example` in `my_module.permissions.yml` if you use this page. Keep the site config's cacheability with the result.

```php
<?php

declare(strict_types=1);

namespace Drupal\my_module\Controller;

use Drupal\Core\Cache\CacheableMetadata;
use Drupal\Core\Config\ConfigFactoryInterface;
use Drupal\Core\Controller\ControllerBase;
use Drupal\Core\StringTranslation\TranslatableMarkup;
use Symfony\Component\Routing\Attribute\Route;

/**
 * Displays the module's example page.
 */
final class ExampleController extends ControllerBase {

  public function __construct(
    private readonly ConfigFactoryInterface $siteConfigFactory,
  ) {}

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
    $site = $this->siteConfigFactory->get('system.site');
    $build = [
      '#markup' => $this->t('Welcome to @site.', ['@site' => $site->get('name')]),
    ];
    CacheableMetadata::createFromObject($site)->applyTo($build);
    return $build;
  }

}
```

If the module must support core below 11.4, remove the route attribute and its imports, use the project's supported DI pattern, and put the equivalent controller route in `my_module.routing.yml`.

```yaml
my_module.example:
  path: '/my-module/example'
  defaults:
    _controller: '\Drupal\my_module\Controller\ExampleController::page'
    _title: 'Example page'
  requirements:
    _permission: 'access my_module example'
  methods: [GET]
```

## Settings form

Keep the `_form` route in `my_module.routing.yml`. Declare `administer my_module` if you use this form. Menu links can refer to the same route name from `my_module.links.menu.yml`.

```yaml
my_module.settings:
  path: '/admin/config/my-module'
  defaults:
    _form: '\Drupal\my_module\Form\SettingsForm'
    _title: 'My Module settings'
  requirements:
    _permission: 'administer my_module'
  options:
    _admin_route: true
```

Declare the permissions needed by the selected routes in `my_module.permissions.yml`.

```yaml
access my_module example:
  title: 'Access the My Module example page'
administer my_module:
  title: 'Administer My Module'
  restrict access: true
```

Put defaults in `config/install/my_module.settings.yml`.

```yaml
enabled: true
limit: 10
```

Put the schema in `config/schema/my_module.schema.yml`.

```yaml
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

Put the form in `src/Form/SettingsForm.php`. `#config_target` connects these form elements to their config properties. `ConfigFormBase` loads the defaults, validates values against the schema, and saves the values.

```php
<?php

declare(strict_types=1);

namespace Drupal\my_module\Form;

use Drupal\Core\Form\ConfigFormBase;
use Drupal\Core\Form\FormStateInterface;

/**
 * Configures My Module.
 */
final class SettingsForm extends ConfigFormBase {

  /**
   * {@inheritdoc}
   */
  public function getFormId(): string {
    return 'my_module_settings';
  }

  /**
   * Identifies the configuration this form edits.
   *
   * @return list<string>
   *   The names of editable configuration objects.
   */
  protected function getEditableConfigNames(): array {
    return ['my_module.settings'];
  }

  /**
   * Builds the module settings form.
   *
   * @param array<string, mixed> $form
   *   The existing form elements.
   * @param \Drupal\Core\Form\FormStateInterface $form_state
   *   The current form state.
   *
   * @return array<string, mixed>
   *   The settings form.
   */
  public function buildForm(array $form, FormStateInterface $form_state): array {
    $form['enabled'] = [
      '#type' => 'checkbox',
      '#title' => $this->t('Enabled'),
      '#config_target' => 'my_module.settings:enabled',
    ];

    $form['limit'] = [
      '#type' => 'number',
      '#title' => $this->t('Limit'),
      '#config_target' => 'my_module.settings:limit',
      '#min' => 1,
      '#max' => 100,
    ];

    return parent::buildForm($form, $form_state);
  }

}
```

## Optional services and plugins

Place reusable business logic in `src/Service/`, with typed constructor dependencies and a service entry in `my_module.services.yml`. Reference existing services by ID and verify the container can instantiate the class.

Put block plugins in `src/Plugin/Block/` and import `Drupal\Core\Block\Attribute\Block`. Use `TranslatableMarkup` for the label and declare the `drupal:block` dependency if the module relies on Block. For plugins with dependencies, check whether the base class and plugin manager support autowiring or need an explicit factory.

## Verify in local development

Prefer automated tests for route discovery, allowed and denied access, and settings form validation and persistence. Use `tests/src/Kernel/` for container, config, plugin, and focused HTTP integration tests, and `tests/src/Functional/` for full user flows. Test the oldest supported Drupal version if the module advertises compatibility.

Run targeted PHPUnit tests and the project's PHPCS, PHPStan, or Rector dry-run checks when those tools are already configured. Use the project's existing commands and rulesets. If the automated suite is unavailable, enable the module in a local test site, rebuild caches with the project's Drush or DDEV command, and document how you verified the changed behavior.
