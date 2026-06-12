# Myko Privacy Policy

**Myko — Meshy Community Assistant**
Last updated: June 12, 2026

Myko is a Discord bot developed and operated by [Axinovium](https://axinovium.ai/) for the [Meshy Community Discord server](https://discord.com/invite/meshy-1080050109062058044).

This policy explains what data Myko processes and how.

## What Myko collects

**[Contributor Program](https://www.meshy.ai/creators) data you send it** (when you apply or submit contributions):
- Discord username and user ID
- Email address
- Links to your media, portfolio, and social profiles (if included)

**Community assistance data:**
- Message content in server channels, processed to provide support answers, translations, and spam/scam moderation
- Direct messages you send to Myko (e.g. Contributor Program applications and notifications)
- Your display name, language preference, and support topic history (to improve repeat interactions)
- Image generation prompts submitted via Myko's commands
- Feedback reactions on Myko's answers

**Moderation data:**
- Records of messages removed for spam/scam violations (user ID, channel, message excerpt, reason)

## What Myko does NOT do

- Myko **cannot** read direct messages between users — only messages in server channels and DMs sent directly to Myko
- Myko is an independent community tool operated by Axinovium. It is not connected to Meshy's private systems (e.g. user accounts or credits backend) — it references only publicly available documentation to provide support
- Myko has **no access to your Meshy account, Meshy's backends, or any payment processing**
- Myko does not collect presence/online status or any data from outside the Meshy Community server
- Any private data gathered by Myko is **not sold and not used for advertising**

## Relationship to Meshy

The only element of the Contributor Program handled by Meshy LLC is the maintenance of the [landing page](https://www.meshy.ai/creators) used to promote the program. All other program systems — including Myko and its backend — are external, operated by Axinovium, and Meshy is not responsible for those parts.

## Data Storage & Security

The Meshy Contributor Program admin platform (and its associated Discord bot, Myko) stores user data on **Lovable Cloud**, which is built on Supabase and hosted on AWS infrastructure.

- **Encryption at rest:** All data — including Discord identifiers, usernames, application submissions, contribution records, and associated metadata — is stored in a managed PostgreSQL database with AES-256 encryption at rest. This applies to the live database, automated backups, and underlying disk volumes.
- **Encryption in transit:** All traffic between the Discord bot, the admin platform, and the database is encrypted using TLS 1.2 or higher.
- **Access controls:** Database access is protected by row-level security policies. Admin access to the platform is restricted to authorized program administrators via Google OAuth, and bot-to-backend communication is authenticated with a private API secret.
- **Data minimization & retention:** We only store the Discord data necessary to operate the Contributor Program (e.g. Discord ID, username, and program-related activity). Audit logs are automatically purged after 180 days, and processed notification records after 90 days.

## Sub-processors

| Provider | Data | Purpose | Privacy Policy |
|---|---|---|---|
| **Anthropic** | Message content from support questions | AI-generated support answers, translation, classification | [Anthropic Privacy Policy](https://www.anthropic.com/legal/privacy) |
| **OpenAI** | Image generation prompts | Image generation commands | [OpenAI Privacy Policy](https://openai.com/policies/privacy-policy/) |
| **Lovable** | Contributor Program data | Backend hosting | [Lovable Privacy Policy](https://lovable.dev/privacy) |
| **Discord** | All bot interactions | Platform | [Discord Privacy Policy](https://discord.com/privacy) |

AI providers process data transiently to generate responses; your data is not used to train AI models.

## Data use and retention

Your data is used and retained only for Myko's program-specific functions — Contributor Program administration, community support, community events/features, and server moderation.

## Contact

For questions about your data, or to request access or deletion, email **axinovium@gmail.com** (include your Discord username).

## Age limits

The Meshy Community server and Myko follow Discord's minimum age requirements (13+, or higher where local law requires).

## Changes

This page is updated whenever Myko's data practices change; material changes are announced in the server.
