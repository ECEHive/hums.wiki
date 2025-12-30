The configuration framework manages user access to application-level options for HUMS (e.g., auto-logout time) and is intended for application configuration rather than system-level settings (e.g., database URL).

## Architecture

### Server-Side

#### Configuration Registry (`packages/features/src/config/registry.ts`)

Central registry for all configuration definitions. Configurations must be registered at startup.

```typescript
ConfigRegistry.register("namespace", configDefinition);
```

#### Configuration Service (`packages/features/src/config/service.ts`)

Handles reading and writing configuration values:

- `get<T>(key: string): Promise<T>` - Get a single value
- `getMany(keys: string[]): Promise<Record<string, unknown>>` - Get multiple values
- `getAll(): Promise<ConfigState>` - Get all values
- `set(key: string, value: unknown): Promise<void>` - Set a single value
- `setMany(values: Record<string, unknown>): Promise<void>` - Set multiple values
- `reset(key: string): Promise<void>` - Reset to default

#### tRPC Routes (`packages/trpc/server/routers/config/`)

API endpoints for configuration management:

- `config.getAll` - Get all definitions and current values
- `config.getValue` - Get a specific value
- `config.setValue` - Update a single value
- `config.setMany` - Update multiple values
- `config.resetValue` - Reset to default

### Client-Side

#### Configuration Page (`apps/client/src/routes/app/configuration.tsx`)

Main page for viewing and editing configurations. Requires `config.read` permission to view.

#### Configuration Panel (`apps/client/src/components/config/configuration-panel.tsx`)

Handles the display and interaction logic:

- Search functionality
- Conditional field rendering
- Optimistic updates
- Save/reset actions

## Creating a New Configuration

### 1. Define the Configuration

Create a new file in `packages/features/src/config/definitions/`:

```typescript
import { ConfigRegistry } from "../registry";
import type { ConfigDefinition } from "../types";

export const myConfig: ConfigDefinition = {
  groups: [
    {
      id: "my-group",
      label: "My Settings",
      description: "Configure my feature",
      icon: "Settings", // Lucide icon name
      fields: [
        {
          key: "my.setting.enabled",
          label: "Enable Feature",
          description: "Turn this feature on or off",
          type: "boolean",
          defaultValue: true,
        },
        {
          key: "my.setting.timeout",
          label: "Timeout (seconds)",
          type: "number",
          defaultValue: 30,
          min: 1,
          max: 300,
          step: 1,
          // Only show when feature is enabled
          showWhen: (values: Record<string, unknown>) =>
            values["my.setting.enabled"] === true,
        },
      ],
    },
  ],
};

// Register the configuration
ConfigRegistry.register("my-feature", myConfig);
```

### 2. Import the Definition

Add the import to `packages/features/src/config/index.ts`:

```typescript
import "./definitions/my-feature";
```

### 3. Use in Your Code

```typescript
import { ConfigService } from "@ecehive/features";

// Get a single value
const timeout = await ConfigService.get<number>("my.setting.timeout");

// Get multiple values
const settings = await ConfigService.getMany([
  "my.setting.enabled",
  "my.setting.timeout",
]);
```

## Field Types

### Text
```typescript
{
  type: "text",
  placeholder: "Enter text...",
}
```

### Textarea
```typescript
{
  type: "textarea",
  placeholder: "Enter longer text...",
}
```

### Number
```typescript
{
  type: "number",
  min: 0,
  max: 100,
  step: 1,
}
```

### Boolean (Checkbox)
```typescript
{
  type: "boolean",
}
```

### Select (Dropdown)
```typescript
{
  type: "select",
  options: [
    { value: "option1", label: "Option 1" },
    { value: "option2", label: "Option 2" },
  ],
}
```

### Multi-select
```typescript
{
  type: "multiselect",
  options: [
    { value: "tag1", label: "Tag 1" },
    { value: "tag2", label: "Tag 2" },
  ],
}
```

## Conditional Fields

Use the `showWhen` function to conditionally display fields:

```typescript
{
  key: "advanced.setting",
  label: "Advanced Setting",
  type: "text",
  defaultValue: "",
  showWhen: (values: Record<string, unknown>) => 
    values["enable.advanced"] === true,
}
```

## Permissions

Two permissions control access to configurations:

- `config.read` - View configurations
- `config.write` - Modify configurations

Add these permissions to roles as needed.

## Database Schema

Configuration values are stored in the `ConfigValue` table:

```prisma
model ConfigValue {
  id    Int    @id @default(autoincrement())
  key   String @unique
  value Json
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

## Caching

The configuration service implements a 1-minute cache to reduce database queries. The cache is automatically invalidated when values are updated.

To manually clear the cache:

```typescript
ConfigService.clearCache();
```
