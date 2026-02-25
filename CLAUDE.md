# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Rails 8.1 fishing tracking application called "Gone Fishin'" where users can:
- Browse and search baits
- Maintain a personal tackle box
- Log fish catches with species, weight, and length
- Like catches from other users
- View activity feed of recent catches

## Development Commands

### Starting the Development Server
```bash
bin/dev
```
This starts the Rails server (port 3000), JavaScript bundler (esbuild), and CSS bundler (Tailwind) via foreman.

### Database
```bash
bin/rails db:migrate        # Run pending migrations
bin/rails db:seed           # Seed the database
bin/rails db:schema:load    # Load schema from db/schema.rb
bin/rails db:reset          # Drop, recreate, load schema, and seed
```

### Asset Building
```bash
yarn build:css              # Build Tailwind CSS
yarn build                  # Build JavaScript with esbuild
```

### Testing
```bash
bin/rails test              # Run all tests
bin/rails test test/models/user_test.rb  # Run a specific test file
```

### Console
```bash
bin/rails console           # Start Rails console
```

### Code Quality
```bash
bundle exec rubocop         # Run Ruby linter
bundle exec brakeman        # Security analysis
bundle exec bundler-audit   # Check for vulnerable dependencies
```

## Architecture

### Data Model
The application has 5 main models with the following relationships:
- **User**: has_many fish_catches, tackle_box_items, likes. Uses bcrypt for authentication (has_secure_password)
- **Bait**: has_many fish_catches. Represents fishing lures/baits with name, category, description, image
- **TackleBoxItem**: join table between User and Bait (user's collection of baits)
- **FishCatch**: belongs_to User and Bait. Tracks species, weight, length. Supported species: Brown Trout, Rainbow Trout, Lake Trout, Largemouth Bass, Smallmouth Bass, Bluegill, Walleye
- **Like**: join table between User and FishCatch

Counter caches are used:
- `baits.tackle_box_items_count` - number of users who have this bait
- `fish_catches.likes_count` - number of likes on a catch

### Authentication
Session-based authentication implemented in ApplicationController:
- `current_user` - returns signed-in user from session
- `signed_in?` - checks if user is authenticated
- `require_signin` - before_action filter to protect routes
- Credentials stored in `session[:user_id]`

### Frontend Stack
- **Tailwind CSS** for styling via PostCSS pipeline
- **Stimulus** (Hotwire) for JavaScript interactions
- **Turbo** (Hotwire) for SPA-like navigation
- **esbuild** for JavaScript bundling
- **Pagy** for pagination

Tailwind is configured with:
- Custom `fishy` font family (SomethingFishy)
- @tailwindcss/forms plugin
- Custom container settings

### Scopes and Filtering
Key model scopes for filtering:
- `Bait.search(params)` - filters by name and category with sorting
- `User#filter_catches(params)` - filters user's catches by bait, species, weight range with sorting
- `FishCatch.with_species`, `with_bait_name`, `with_weight_between` - composable scopes

### Custom Features
- **Virtual attributes**: `my_tackle_box_item` on Bait and `my_like` on FishCatch are set by User methods to avoid N+1 queries when displaying current user's associations
- **Custom form errors**: `config/initializers/form_errors.rb` renders inline validation errors with custom styling
- **Activity feed**: `/activity` shows recent catches from all users with pagination

### Routes Structure
- Root: `baits#index`
- Resources: baits, tackle_box_items, fish_catches (with nested likes), users
- Authentication: `/signin`, `/signup`, session resource
- Special: `/activity` for activity feed

## Database
Uses SQLite3 for development. Schema managed by Active Record migrations.

## Asset Pipeline
Uses Propshaft for asset serving. Built assets go to `app/assets/builds/`.

## Styling Guidelines
- Do NOT apply multiple Tailwind classes directly in templates. For elements needing multiple classes, create custom classes using @apply directive in stylesheets
- Custom CSS lives in `app/assets/stylesheets/custom.css`
