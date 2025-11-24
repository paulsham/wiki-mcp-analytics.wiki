Welcome! This wiki contains the complete analytics event tracking specification for our application. Product managers and data scientists maintain event definitions here, which are automatically transformed into formats that developers can query via Claude.

## 📚 Specification Pages

The analytics specification is organized into three pages:

1. **[Events](Events)** - All tracking events organized by category (e.g., Registration, Onboarding, Purchase)
2. **[Property Groups](Property-Groups)** - Reusable sets of properties (e.g., `user_context`, `device_info`)
3. **[Properties](Properties)** - Individual property definitions with types and constraints

## 🔄 How It Works
```
Wiki Edit → GitHub Actions (daily at 5 AM UTC) → Transform to CSV/JS → Developers query via Claude
```

Specs are automatically synchronized daily at 5 AM UTC. For urgent updates, contact a developer to trigger the sync manually.

## ✏️ Editing Guidelines

### Format Rules
- Use markdown tables (one row per item)
- Separate multiple values with `<br>` (not commas)
- All properties must be defined in [Properties](Properties) before use
- Reference property groups by name in events

### Adding a New Event
1. Go to [Events](Events) page
2. Find the appropriate table (or create a new one)
3. Add a row with: Event Name, Description, Property Groups, Additional Properties, Notes
4. Ensure all properties (in groups + additional) are defined in [Properties](Properties)
5. Save the page

### Adding a New Property
1. Go to [Properties](Properties) page
2. Add a row with: Property Name, Type, Constraints, Description, Usage
3. For constraints: use `enum: value1|value2|value3` or `regex: pattern` or `-` for none
4. Save the page

### Creating a Property Group
1. Go to [Property-Groups](Property-Groups) page
2. Add a row with: Group Name, Description, Properties (list property names with `<br>`)
3. Ensure all listed properties exist in [Properties](Properties)
4. Save the page

## 📋 Common Tasks

**I want to track a new user action:**
→ Add event to [Events](Events), ensure properties are defined

**I need a new property:**
→ Add to [Properties](Properties) first, then use in events

**Multiple events use the same properties:**
→ Create a property group in [Property-Groups](Property-Groups)

## 🔍 Example Format

### Events Table
| Event Name | Event Description | Property Groups | Additional Properties | Notes |
|------------|-------------------|-----------------|----------------------|-------|
| user_login | User logged in successfully | user_context<br>device_info | login_method<br>session_duration | Fire after authentication succeeds |

### Property Groups Table
| Group Name | Description | Properties |
|------------|-------------|------------|
| user_context | Common user properties | user_id<br>email<br>account_tier |

### Properties Table
| Property Name | Type | Constraints | Description | Usage |
|---------------|------|-------------|-------------|-------|
| user_id | string | regex: ^[0-9a-f-]{36}$ | Unique user identifier | Include in all user events |

## 📝 Best Practices: Naming and Usage

# Analytics Best Practices

## Events

**Naming:**
1. Use `object_action` format with **past tense** verbs (e.g., `button_clicked`, `video_played`)
2. Use snake_case consistently across all events
3. Be specific and descriptive—avoid generic names like `done` or `complete`

**Usage:**
1. One event should represent one specific action. We can group related events downstream.
2. Don't create redundant events that could be differentiated by properties. Conditional properties are difficult to QA.
3. Keep event volume manageable (typically 50-150 core events)

## Event Properties

**Naming:**
1. Use snake_case consistently and include units when relevant (e.g., `video_duration_seconds`)
2. Be explicit and descriptive—avoid ambiguous names
3. Use consistent terminology across all properties (e.g., always `user_id`, never `userId`)

**Usage:**
1. Send only relevant context for each specific event
2. Use consistent data types across all events (string, number, boolean)
3. Avoid null values—omit properties instead

## Property Groups

**Naming:**
1. Use clear, category-based names (e.g., `user_properties`, `device_properties`)
2. Keep names concise but descriptive
3. Use singular form (e.g., `subscription` not `subscriptions`)

**Usage:**
1. Group related properties that are set/updated together
2. Use for properties that apply across multiple events, not single-use data
3. Update group properties when state changes, not with every event