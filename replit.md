# Overview

MediaRedeemBot is a Telegram bot application that manages video content distribution through a token-based redemption system. The bot requires users to join specific Telegram channels before accessing content, implements a referral program, and uses unique codes for video redemption. Built with Node.js and TypeScript, it integrates with Replit Object Storage for data persistence.

**Status**: ✅ Fully operational (last updated: December 24, 2025)

# Recent Changes

**December 24, 2025**
- Added image (.jpeg, .png) and file (.pdf, .doc, etc.) code generation
- Admins can now send images and files (same workflow as videos)
- Added admin settings menu (/adminsettings command) with 3 toggle controls:
  - **Referral threshold** toggle: Adjust how many friends users need to refer for unlimited tokens
  - **Unlimited days** toggle: Adjust how many days users get unlimited tokens
  - **Auto-delete time** toggle: Adjust message deletion time (default 10 seconds)
- Settings saved persistently in settings.json
- Updated code redemption to work with all media types (video, image, file)
- All messages now use the admin-configured auto-delete time instead of hardcoded 10 seconds
- Each media type shows appropriate emoji and message

**November 23, 2025**
- Fixed critical initialization race condition by restructuring bot.ts to load data before starting polling
- Installed Node.js 20 and all dependencies
- Switched to file-based persistent storage for 100% reliable data retention
- Set up environment variables (TELEGRAM_BOT_TOKEN, ADMIN_TELEGRAM_ID)
- Removed unsupported 'supports_streaming' option from video sending
- Bot now saves all data immediately
- Data stored in: `/bot-data/` directory (users.json, videos.json, admins.json, images.json, files.json, settings.json)
- Bot initializes cleanly: loads data → creates bot instance → starts polling

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Backend Architecture

**Technology Stack:**
- Runtime: Node.js (>=20.9.0)
- Language: TypeScript with ES2022 modules
- Bot Framework: node-telegram-bot-api for Telegram integration
- Additional Libraries: Mastra framework (dev dependency), Inngest for workflow orchestration

**Module System:**
The application uses ES2022 modules (`"type": "module"` in package.json) with bundler module resolution, enabling modern JavaScript import/export syntax throughout the codebase.

**Entry Point:**
The main application starts via `tsx src/bot.ts`, using TSX for TypeScript execution without pre-compilation.

## Data Storage

**Storage Solution: Replit Object Storage**
- Uses `@replit/object-storage` client for persistent data
- Three primary data stores:
  - `videos.json` - Maps redemption codes to video file IDs
  - `users.json` - Stores user data including tokens, referrals, and usage history
  - `admins.json` - Maintains admin user list

**Data Models:**
- `VideoData`: Contains fileId and unique redemption code
- `UserData`: Tracks userId, token balance, referral count, referrer ID, unlimited access expiry, used codes array, and join timestamp

**Rationale:** Object storage was chosen over a traditional database for simplicity and seamless Replit integration. This approach works well for the bot's moderate data volume and straightforward access patterns.

## Authentication & Authorization

**User Verification:**
- Channel membership verification required before content access
- Users must join `@Actressmarvel` and `@pornstarsmarvel` channels
- Admin authentication via environment variable `ADMIN_TELEGRAM_ID`

**Access Control Levels:**
1. Regular users - Token-based access to videos
2. Unlimited users - Time-limited unrestricted access
3. Admin users - Content management capabilities

## External Dependencies

**Telegram Bot API:**
- Primary interface: `node-telegram-bot-api` library
- Bot token stored in `TELEGRAM_BOT_TOKEN` environment variable
- Handles all user interactions and message delivery

**Replit Services:**
- Object Storage for data persistence
- Environment variables for configuration

**Mastra Framework (Development):**
- Agent orchestration framework included as dev dependency
- Provides workflow and trigger capabilities
- Includes Slack and Telegram trigger integrations in `src/triggers/`

**AI & Search Capabilities:**
- Vercel AI SDK (`ai` package) for AI interactions
- Exa search integration (`exa-js`) for content discovery
- Axios for HTTP requests

**Infrastructure:**
- Inngest for background job processing and workflows
- Pino logger for structured logging
- Dotenv for environment configuration

**Type Safety:**
- Full TypeScript support with type definitions for Telegram API and PostgreSQL
- Zod for runtime schema validation