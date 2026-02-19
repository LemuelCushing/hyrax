# Hyrax Repository Reading Guide

A guided tour of the Hyrax codebase for new contributors. This document tells
you *what to read, in what order, and why*---so you can build a working mental
model of the system before diving into any one area.

If you are new to the Samvera ecosystem, **start with the Glossary** at the end
of this document. It defines every domain-specific term you will encounter.

---

## Prerequisites

Before you begin, make sure you understand:

- **Ruby on Rails Engines** --- Hyrax is *not* a standalone app; it is a Rails
  Engine that gets mounted inside a host application (called a "Hyrax-based
  application"). See the
  [Rails Engines guide](https://guides.rubyonrails.org/engines.html).
- **The terms in the Glossary below** --- Samvera, Valkyrie, Blacklight, Solr,
  Fedora, PCDM, etc. are all defined at the end of this guide.

---

## Phase 1: Orientation (the 10,000-foot view)

Start with these files to understand what Hyrax is and how the engine boots.

### 1. `README.md`

Read the whole thing. It is short. Key takeaways:

- Hyrax is a Rails Engine, not a web app.
- It creates repository object types on demand with configurable workflows and
  flexible metadata.
- The Samvera community Slack (#dev) is where questions get answered.

### 2. `hyrax.gemspec`

Skim the runtime dependencies. Group them mentally:

| Category | Key gems |
|---|---|
| Rails / Web | `rails`, `blacklight`, `blacklight-gallery` |
| Repository / Fedora | `active-fedora`, `hydra-head`, `hydra-works`, `hydra-derivatives` |
| Valkyrie (new ORM) | `valkyrie` |
| File handling | `carrierwave`, `browse-everything`, `hydra-file_characterization` |
| IIIF | `iiif_manifest`, `openseadragon` |
| Forms | `reform`, `reform-rails` |
| Workflow / Events | `dry-events`, `dry-validation`, `dry-monads` |
| Auth | `cancancan` (via `hydra-head`) |
| Feature flags | `flipflop` |
| Search | `blacklight` (which wraps Solr) |
| Background jobs | `redis`, `redis-namespace`, `redlock` |

This tells you the technology stack at a glance.

### 3. `lib/hyrax.rb`

This is the entry point of the gem. Read every line. It is ~150 lines. Pay
attention to:

- **Autoloaded modules** (lines 40-57) --- these are the top-level namespaces
  you will encounter everywhere: `Collections`, `Configuration`, `Forms`,
  `Listeners`, `Workflow`, `SchemaLoader`, etc.
- **`Hyrax.config`** --- the central configuration accessor.
- **Valkyrie wiring** --- `Hyrax.persister`, `Hyrax.metadata_adapter`,
  `Hyrax.query_service`, `Hyrax.storage_adapter`, `Hyrax.custom_queries`.
  These are the primary interfaces for data access.
- **`Hyrax.publisher`** --- the event bus (Dry::Events). This is how the
  engine communicates internally and how host apps hook into lifecycle events.

### 4. `lib/hyrax/engine.rb`

~146 lines. Read it in order:

1. `isolate_namespace Hyrax` --- standard engine isolation.
2. Gem requires (lines 6-25) --- a second wave of dependencies loaded at
   engine boot.
3. Rescue responses (lines 46-51) --- maps exceptions to HTTP status codes.
4. `after_initialize` block --- persists registered roles and overrides the
   `CatalogController` search state.
5. `initializer 'requires'` --- conditionally loads **Wings**, **Freyja**, and
   **Frigg** (the persistence bridge layers).
6. `initializer 'configure'` --- wires Hyrax config values into
   Hydra::Derivatives, ActiveFedora, and Noid::Rails.

### 5. `lib/hyrax/configuration.rb`

This is ~1,335 lines, but the top comment (lines 6-60) gives you the roadmap.
Configuration is grouped into:

- Analytics, Files, Groups, Identifiers, IIIF, Local Storage, System
  Dependencies, Theme, Valkyrie

You do not need to read every accessor now. Skim to understand the *categories*
of things that are configurable, and return here when you need to know how a
specific feature is toggled.

---

## Phase 2: The Domain Model

### 6. `app/models/hyrax/resource.rb`

The base Valkyrie resource. All Hyrax domain objects inherit from this. Read it
to understand the core attributes every resource carries.

### 7. `app/models/hyrax/work.rb`

The Work model. Read the comments carefully --- they document the relationships
(member_ids, admin_set_id, etc.) and the PCDM model that Hyrax implements.

### 8. `app/models/hyrax/file_set.rb` and `app/models/hyrax/file_metadata.rb`

FileSets hold files. FileMetadata describes individual files (original,
thumbnail, extracted text, etc.).

### 9. `app/models/hyrax/pcdm_collection.rb` and `app/models/hyrax/administrative_set.rb`

Collections group works. Administrative Sets provide governance (who can
deposit, what workflow applies, default visibility, etc.).

### 10. Legacy ActiveFedora models

The `app/models/concerns/hyrax/` directory contains the ActiveFedora-era model
concerns:

- `work_behavior.rb` --- behavior mixed into AF work models
- `file_set_behavior.rb` --- behavior for AF file sets
- `collection_behavior.rb` --- behavior for AF collections
- `basic_metadata.rb` / `core_metadata.rb` --- the metadata property
  definitions

These are still active in Wings-based deployments. Reading them gives you
context for the Valkyrie equivalents.

### 11. Sipity workflow models (`app/models/sipity/`)

Sipity is the workflow engine. Key models:

- `Sipity::Workflow` --- a named workflow (e.g., "default", "mediated_deposit")
- `Sipity::WorkflowState` --- a state in a workflow (e.g., "pending_review")
- `Sipity::WorkflowAction` --- a transition between states
- `Sipity::Entity` --- ties a domain object to a workflow
- `Sipity::Agent` --- a user or group participating in a workflow

Read these model files before attempting to understand workflow logic elsewhere.

---

## Phase 3: How Things Happen (operations & patterns)

### 12. The Actor Stack (`app/actors/hyrax/actors/`)

This is one of Hyrax's most distinctive patterns. Actors form a middleware-like
chain that processes work creation, update, and deletion.

**Read in this order:**

1. `abstract_actor.rb` --- defines the interface (`create`, `update`,
   `destroy`)
2. `base_actor.rb` --- the terminal actor that actually persists the object
3. A few concrete actors to see the pattern:
   - `interpret_visibility_actor.rb` --- translates form visibility params
     into permissions/embargoes/leases
   - `attach_members_actor.rb` --- handles member (child) relationships
   - `collections_membership_actor.rb` --- adds the work to collections
   - `create_with_files_actor.rb` --- attaches uploaded files
4. `terminator.rb` --- the no-op end of the chain

The stack is assembled in
`app/services/hyrax/default_middleware_stack.rb` --- read that to see the
default ordering.

### 13. Transactions (`lib/hyrax/transactions/`)

Transactions are the Valkyrie-era replacement for actors. They use
`dry-transaction` / `dry-monads` for composable, result-oriented steps.

Key files:

- `container.rb` --- registers all transaction steps
- `work_create.rb`, `work_update.rb`, `work_destroy.rb`
- `collection_create.rb`, `collection_destroy.rb`
- `steps/` --- individual transaction steps (small, single-purpose)

### 14. The Event Bus (`lib/hyrax/publisher.rb`)

~80 lines of documentation plus event registrations. Read the doc comments
(they are excellent) to understand:

- Event namespaces: `batch.*`, `collection.*`, `file.*`, `file.set.*`,
  `object.*`
- How to publish: `Hyrax.publisher.publish('object.deposited', object: obj, user: u)`
- How to subscribe: block-based or listener-object-based

Then look at `app/listeners/` (if present) or grep for `Hyrax.publisher` to
see how the engine and host apps consume events.

### 15. Services (`app/services/hyrax/`)

50+ service classes encapsulate business logic. These are where most of the
"real work" happens. Start with:

- `admin_set_create_service.rb` --- creating an AdminSet (complex: involves
  permission templates, default workflows, collection types)
- `edit_permissions_service.rb` --- modifying access controls
- `embargo_manager.rb` --- embargo lifecycle (apply, enforce, deactivate)
- `collections_service.rb` --- collection operations
- `default_middleware_stack.rb` --- assembles the actor stack

### 16. Jobs (`app/jobs/hyrax/`)

Background work. These are standard ActiveJob classes:

- `grant_edit_job.rb` / `grant_read_job.rb` --- permission propagation
- `propagate_change_depositor_job.rb` --- ownership transfer
- `queued_indexing_job.rb` --- deferred Solr indexing

---

## Phase 4: Search & Discovery

### 17. Search Builders (`app/search_builders/hyrax/`)

Hyrax uses Blacklight for search. Search Builders compose Solr query
parameters through a pipeline of "processor chain" methods.

Start with:

- `search_builder.rb` --- the base builder
- `catalog_search_builder.rb` --- what powers the main catalog
- `collection_member_search_builder.rb` --- finding members of a collection

Then explore the `dashboard/` and `my/` subdirectories for user-scoped
searches.

### 18. Indexers (`app/indexers/hyrax/`)

Indexers convert domain objects into Solr documents. The base classes:

- `valkyrie_indexer.rb` --- base Valkyrie indexer
- `valkyrie_work_indexer.rb` --- work-specific fields
- `valkyrie_file_set_indexer.rb` --- file set fields

Concerns in `app/indexers/concerns/hyrax/` add reusable indexing behavior
(basic metadata, permissions, visibility, workflow state, thumbnails).

---

## Phase 5: The Web Layer

### 19. Controllers (`app/controllers/hyrax/`)

~31 controllers. Key ones:

- `homepage_controller.rb` --- the landing page
- `dashboard_controller.rb` --- the user dashboard
- `collections_controller.rb` --- collection CRUD + display
- `file_sets_controller.rb` --- file set management
- `downloads_controller.rb` --- file delivery (handles auth, single-use links)
- `workflow_actions_controller.rb` --- advancing workflow state
- `batch_uploads_controller.rb` --- bulk ingest

Admin controllers live under `app/controllers/hyrax/admin/`.

### 20. Forms (`app/forms/hyrax/forms/`)

Form objects (built on Reform) bridge the UI and domain models:

- `resource_form.rb` --- the Valkyrie-era base form
- `work_form.rb` --- work creation/editing
- `collection_form.rb` --- collection creation/editing
- `permission_template_form.rb` --- manages permission templates (complex)

### 21. Presenters (`app/presenters/hyrax/`)

44+ presenter classes. The presenter layer handles view-model logic:

- `work_show_presenter.rb` --- the primary work display object
- `collection_presenter.rb` --- collection display
- `iiif_manifest_presenter.rb` --- IIIF manifest generation
- `file_set_presenter.rb` --- file set display

### 22. Views (`app/views/`)

ERB templates organized by controller. Browse to see how presenters and helpers
are used in practice.

### 23. Helpers (`app/helpers/hyrax/`)

34 helper modules. These provide view-level convenience methods for rendering
metadata, permissions, citations, etc.

---

## Phase 6: The Persistence Bridge

### 24. Wings (`lib/wings/`)

Wings is the bridge that lets Hyrax run against ActiveFedora while the codebase
migrates to Valkyrie. Key files:

- `setup.rb` --- how Wings registers itself with Valkyrie
- `active_fedora_converter.rb` --- converts Valkyrie resources to AF objects
- `orm_converter.rb` --- converts AF objects to Valkyrie resources
- `valkyrie/` --- Wings' Valkyrie metadata adapter, persister, query service
- `model_transformer.rb` --- maps between AF and Valkyrie model classes

### 25. Freyja (`lib/freyja.rb` + `lib/freyja/`)

An alternative Valkyrie adapter (PostgreSQL-based). Read `lib/freyja.rb` for
the entry point and explore the persister/query service implementations.

### 26. Frigg (`lib/frigg.rb` + `lib/frigg/`)

Another Valkyrie adapter variant. Same structure as Freyja.

---

## Phase 7: Configuration & Infrastructure

### 27. Routes (`config/routes.rb`)

~250 lines. Defines all engine routes:

- Root goes to `homepage#index`
- Dashboard routes under `/dashboard/`
- Admin routes under `/admin/`
- My-content routes under `/dashboard/my/`
- API routes for Arkivo/Zotero integration

### 28. Feature Flags (`config/features.rb`)

Uses the `flipflop` gem. Skim to see what features can be toggled (IIIF,
analytics, batch uploads, etc.).

### 29. Locales (`config/locales/`)

I18n translation files. Useful for understanding user-facing terminology.

---

## Phase 8: Testing

### 30. Test Suite (`spec/`)

~857 spec files mirroring the `app/` and `lib/` structure:

```
spec/
  abilities/       -- CanCanCan authorization specs
  actors/          -- Actor stack specs
  controllers/     -- Controller specs
  factories/       -- FactoryBot definitions (start here to see how test
                      objects are built)
  features/        -- Integration / acceptance specs (Capybara)
  forms/           -- Form object specs
  indexers/        -- Indexer specs
  models/          -- Model specs
  presenters/      -- Presenter specs
  search_builders/ -- Search builder specs
  services/        -- Service specs
```

**Recommended starting points:**

- `spec/factories/` --- shows you how to construct valid test objects; this
  is the fastest way to learn what attributes matter.
- Pick any service or actor you read above and read its corresponding spec.
  The specs often document edge cases and expected behavior better than the
  source code comments.

### 31. Test Applications

- `.dassie/` --- the primary test application used in CI. This is a real Rails
  app that mounts Hyrax. Browse it to see how a host application configures
  and uses the engine.
- `.koppie/` --- a secondary test application.

---

## Phase 9: In-Repo Documentation

### 32. `documentation/`

- `developing-your-hyrax-based-app.md` --- how to set up a development
  environment
- `flexible_metadata.md` --- the flexible/M3 metadata system
- `MAINTENANCE.md` --- the project's maintenance and support policy
- `legacyREADME.md` --- historical documentation

---

## Quick-Reference: Key Patterns

| Pattern | Where | Purpose |
|---|---|---|
| **Actor Stack** | `app/actors/` | Middleware chain for object create/update/destroy |
| **Transactions** | `lib/hyrax/transactions/` | Valkyrie-era composable business operations |
| **Event Bus** | `lib/hyrax/publisher.rb` | Pub/sub for lifecycle events |
| **Search Builders** | `app/search_builders/` | Composable Solr query construction |
| **Presenters** | `app/presenters/` | View-model layer (Draper-style) |
| **Form Objects** | `app/forms/` | Reform-based form state & validation |
| **Indexers** | `app/indexers/` | Domain object to Solr document mapping |
| **Custom Queries** | `app/services/hyrax/custom_queries/` | Valkyrie query extensions |
| **Wings Bridge** | `lib/wings/` | ActiveFedora <-> Valkyrie interop |
| **Feature Flags** | `config/features.rb` | Flipflop-based feature toggles |

---

## Quick-Reference: Key Entry Points

| What you want to do | Start here |
|---|---|
| Understand the config options | `lib/hyrax/configuration.rb` |
| See how a work gets created | `lib/hyrax/transactions/work_create.rb` or `app/actors/` |
| See how search works | `app/search_builders/hyrax/catalog_search_builder.rb` |
| See how permissions work | `app/models/concerns/hyrax/ability.rb` and `app/services/hyrax/edit_permissions_service.rb` |
| See how workflows work | `app/models/sipity/` and `app/services/hyrax/workflow/` |
| See how IIIF manifests are built | `app/presenters/hyrax/iiif_manifest_presenter.rb` |
| See how files get characterized | `app/services/hyrax/characterization/` |
| See how derivatives are generated | `app/services/hyrax/file_set_derivatives_service.rb` |
| See how embargoes/leases work | `app/services/hyrax/embargo_manager.rb` |
| Hook into lifecycle events | `lib/hyrax/publisher.rb` |
| Add a feature flag | `config/features.rb` |
| Run the test suite | `spec/` (with `.dassie/` as the host app) |

---

## Suggested Reading Order (condensed)

1. `README.md`
2. `lib/hyrax.rb` -> `lib/hyrax/engine.rb` -> `lib/hyrax/configuration.rb` (skim)
3. `app/models/hyrax/resource.rb` -> `work.rb` -> `file_set.rb` -> `pcdm_collection.rb`
4. `app/models/sipity/` (workflow models)
5. `app/actors/hyrax/actors/` (actor stack pattern)
6. `lib/hyrax/transactions/` (transaction pattern)
7. `lib/hyrax/publisher.rb` (event bus)
8. `app/services/hyrax/` (business logic)
9. `app/search_builders/hyrax/` (Solr query composition)
10. `app/controllers/hyrax/` + `app/forms/` + `app/presenters/` (web layer)
11. `lib/wings/` (persistence bridge)
12. `spec/factories/` + a few specs of your choice (testing)
13. `.dassie/` (see a real host application)

---

## Glossary

Terms are ordered so that foundational concepts come first and later entries
can reference earlier ones.

### Samvera

The open-source community that builds and maintains Hyrax and its surrounding
ecosystem of gems. "Samvera" is the umbrella --- Hyrax is its flagship digital
repository framework. Community coordination happens on Slack (#dev channel)
and through working groups.

### Fedora (the repository, not the Linux distro)

A server for storing, managing, and preserving digital content. Fedora stores
objects and their metadata as linked-data resources. In Hyrax, the gem
**ActiveFedora** provides an ORM-like interface to a Fedora server --- you
interact with `ActiveFedora::Base` subclasses much like `ActiveRecord` models.
Hyrax is migrating *away* from ActiveFedora toward Valkyrie (see below).

### Solr

A full-text search and indexing engine (Apache project). Hyrax writes
"documents" to Solr (via **indexers** in `app/indexers/`) and reads them back
(via **search builders** in `app/search_builders/`). Every time a work,
collection, or file set is saved, it gets indexed into Solr so it can be
discovered through the UI.

### Blacklight

A Ruby on Rails engine that provides the **search and discovery UI** on top of
Solr. It handles search results pages, faceted filtering, pagination, and
bookmarks. In Hyrax, every search page you see (the catalog, the dashboard,
"my works") is powered by Blacklight. The `CatalogController` that Hyrax
configures is a Blacklight controller.

### PCDM (Portland Common Data Model)

A data model that defines how digital objects relate to each other:

- **Collections** contain Works and/or other Collections
- **Works** (Objects) contain FileSets
- **FileSets** contain Files (the actual bitstreams)

This hierarchy is the backbone of Hyrax's domain model. When you see
`Hyrax::Work`, `Hyrax::FileSet`, `Hyrax::PcdmCollection` --- those are PCDM
concepts.

### Hydra

A suite of Ruby gems that predates Hyrax and provides foundational plumbing:

| Gem | What it does |
|---|---|
| `hydra-head` | Core authorization and access controls |
| `hydra-works` | Implements the PCDM object model |
| `hydra-derivatives` | Generates thumbnails, PDFs, video transcodes, etc. |
| `hydra-editor` | Metadata editing forms |
| `hydra-file_characterization` | Extracts technical metadata from files (via FITS) |

Hyrax builds on top of these Hydra gems rather than reimplementing their
functionality.

### Valkyrie

A persistence abstraction layer (like an ORM, but backend-agnostic). Instead
of tying models to one database, Valkyrie lets you swap storage backends
through **adapters**:

- **Metadata adapter** --- where object metadata is stored (Postgres, Fedora,
  memory, etc.)
- **Storage adapter** --- where files are stored (disk, S3, Fedora, etc.)
- **Persister** --- writes resources
- **Query service** --- reads/finds resources
- **Indexing adapter** --- pushes resources to a search index (Solr)

Hyrax exposes these via `Hyrax.persister`, `Hyrax.query_service`,
`Hyrax.storage_adapter`, and `Hyrax.index_adapter`. Valkyrie models inherit
from `Valkyrie::Resource` (not `ActiveRecord::Base`).

### Wings

The **bridge** between legacy ActiveFedora and modern Valkyrie. Wings lets
Hyrax run both systems simultaneously during the migration:

- Converts Valkyrie resources to ActiveFedora objects (and back)
- Registers a Valkyrie metadata adapter that delegates to ActiveFedora under
  the hood
- Maintains a model registry mapping AF classes to Valkyrie classes

Wings is **deprecated** and will be removed once the ActiveFedora migration is
complete. It can be disabled with `Hyrax.config.disable_wings = true`.
Located in `lib/wings/`.

### Goddess

A base module providing shared metadata-adapter and query-service logic that
**Freyja** and **Frigg** both build on. It handles delegating queries to
multiple backend services and transforming results between model types.
Located in `lib/goddess/`.

### Freyja

A Valkyrie metadata adapter that stores objects in **PostgreSQL** while
maintaining Wings/ActiveFedora compatibility. It extends Goddess and wraps
`Valkyrie::Persistence::Postgres::Persister`. Use Freyja when your Hyrax
deployment uses Postgres as the primary metadata store. Located in
`lib/freyja/`. Can be disabled with `Hyrax.config.disable_freyja = true`.

### Frigg

A Valkyrie metadata adapter that stores objects in **Fedora** while maintaining
Wings/ActiveFedora compatibility. It extends Goddess and wraps
`Valkyrie::Persistence::Fedora::Persister`. Use Frigg when your Hyrax
deployment uses Fedora as the primary metadata store. Located in `lib/frigg/`.
Can be disabled with `Hyrax.config.disable_frigg = true`.

### Sipity

The **workflow engine** inside Hyrax. It models deposit and review workflows as
finite state machines:

- `Sipity::Workflow` --- a named workflow (e.g., "default", "mediated_deposit")
- `Sipity::WorkflowState` --- a state within a workflow (e.g., "pending_review",
  "deposited")
- `Sipity::WorkflowAction` --- a transition between states (e.g., "approve",
  "request_changes")
- `Sipity::Entity` --- links a domain object (Work) to its current workflow
  state
- `Sipity::Agent` --- a user or group that participates in a workflow

Located in `app/models/sipity/`.

### IIIF (International Image Interoperability Framework)

A set of standards for serving images, audio, and video across institutions.
Hyrax generates **IIIF manifests** (JSON documents describing an object and its
files) so that any IIIF-compatible viewer can display repository content.
`IiifManifestPresenter` in `app/presenters/hyrax/` builds these manifests.
OpenSeadragon is the default image viewer.

### NOID (Nice Opaque Identifier)

A scheme for generating short, opaque, persistent identifiers (e.g.,
`x920fw85p`). Hyrax uses the `noid-rails` gem to mint identifiers for works,
file sets, and collections. Configured via `Hyrax.config.noid_template`.

### Questioning Authority (QA)

A gem for looking up **controlled vocabulary** terms from external authority
sources (Library of Congress, VIAF, Geonames, etc.). In Hyrax, QA powers
autocomplete in metadata fields so users select standardized terms instead of
typing free text. Custom authorities live in `app/authorities/qa/`.

### Dassie

The **primary test application** (in `.dassie/`). It is a real Rails app that
mounts Hyrax as an engine. CI runs tests against Dassie. Browse it to see how
a host application configures Hyrax --- its `Gemfile`, initializers, and
generated models show the integration surface.

### Koppie

A **secondary test application** (in `.koppie/`). Similar to Dassie but used to
test against newer Rails versions (7.2+) and alternative configurations.

### Reform

A Ruby gem for building **form objects** that sit between the web form and the
domain model. In Hyrax, Reform forms (`app/forms/hyrax/forms/`) handle
validation, nested attributes, and coercion independently of the persistence
layer. This means the same form class works whether the backend is
ActiveFedora or Valkyrie.

### Flipflop

A **feature flag** gem. Hyrax defines toggleable features in
`config/features.rb` (e.g., `batch_upload`, `proxy_deposit`,
`cache_work_iiif_manifest`). Admins can flip these on/off at runtime through
the admin dashboard without redeploying code.

### Draper

A **decorator/presenter** gem. Some Hyrax presenters (like
`IiifManifestPresenter`) inherit from `Draper::Decorator` and wrap a model
object, adding view-specific methods while delegating everything else to the
wrapped object.
