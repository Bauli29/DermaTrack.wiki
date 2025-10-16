# Appendix D: Database Schema

## Entity Relationship Diagram (ERD)
*[Placeholder - Insert complete ERD here showing all entities and relationships]*

---

## Core Entities

### Users Table
*[Placeholder - Insert Users table structure here]*

**Proposed Fields:**
```sql
-- Example structure (to be refined)
users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    is_active BOOLEAN DEFAULT TRUE
);
```

### Body Areas Table
*[Placeholder - Insert Body Areas table structure here]*

...

**Back to:** [Supporting Information](./4-Supporting-Information)