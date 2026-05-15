# TES Schema System

## 🗄️ Database Standards
- **Naming**: snake_case for tables and columns.
- **Primary Keys**: UUID (gen_random_uuid()).
- **Timestamps**: `created_at` and `updated_at` (using triggers).
- **Security**: RLS is mandatory for all public tables.

## 📁 Migration Structure
All migrations are stored in `/supabase/migrations/` using timestamped names (e.g., `20240101000000_create_profiles.sql`).

## 🛠️ Principles
- **Idempotency**: Every migration must be repeatable.
- **Relational Integrity**: Use Foreign Keys explicitly.
- **Indexing**: All `eq` and `order` columns must have indexes.
