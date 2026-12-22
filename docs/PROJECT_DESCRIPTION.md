# Social Manager Thing (simple-social-thing)

## Goal

Social Manager Thing is a full-stack social media manager for small businesses, agencies, and solo creators. It focuses on Instagram Business accounts: connect an account, create or import content, schedule and publish posts, generate captions and images with AI, and manage a team on paid plans. The product replaces several separate tools with one workspace for planning, publishing, and measuring social content.

## Existing Features

- **Account login and team roles**: Google and Facebook login, team management APIs, and Admin, Editor, and Viewer roles enforced for shared workspaces.
- **Meta and social account connections**: Meta/Facebook OAuth for Instagram Business accounts, secure server-side token storage, and connection management for Facebook Pages, Instagram, TikTok, YouTube, and Pinterest.
- **Content library and post workflow**: Import or sync social content into a unified library, keep drafts, schedule posts, publish now, and track published and failed items.
- **Async publishing with live updates**: Publish jobs run on the Go backend and stream progress to the browser through the Cloudflare Worker WebSocket endpoint.
- **Instagram Agent**: Streaming AI chat and generation for posts, captions, hashtags, and content strategy, plus optional OpenAI-compatible image generation, profile and media insights, and a Meta token refresh action.
- **Video tools**: An in-browser video editor page and a dedicated Instagram video publishing view with an uploaded media picker.
- **Music studio**: Suno integration for generating music tracks and tasks, with a music library page and backend track storage.
- **Stripe billing**: Free, Standard, and Pro tiers with daily post limits, checkout, invoices, cancellation, custom plan requests, plan administration, and webhook handling.
- **Admin console**: User management, system analytics, plan management, custom plan requests, and system settings screens.
- **Platform and operations**: React/Vite frontend, Cloudflare Worker API gateway and asset host, Go API with PostgreSQL migrations run on startup, BDD tests, and Jenkins deployment to Cloudflare.

## Next Steps

1. **Instagram carousels and Reels**: Add multi-image carousel and short video Reels publishing through the Graph API. The PRD defers carousels and this is the most requested content format gap for Instagram managers.
2. **Content calendar with best-time suggestions**: Add a month and week calendar that shows drafts, scheduled posts, and published items, with recommended posting times. This turns the scheduling tools into a plan-at-a-glance workflow.
3. **Unified inbox for comments and DMs**: Bring comments, mentions, and direct messages from connected accounts into one triage screen with reply and assign actions. The marketing feature page promises a unified inbox, but the app does not provide it yet.
4. **Agency approval workflow**: Let Editors submit drafts for Admin approval and add shareable client review links with comments. Agencies need a review step before content goes live.
5. **Bulk CSV import and an automation API**: Let teams upload a CSV of posts and media URLs, and offer scoped API keys or webhooks for scheduled publishing. This helps larger agencies and removes manual entry.
6. **Performance analytics and AI recommendations**: Show reach, engagement, and best-performing posts per account, then let the Instagram Agent suggest follow-up posts based on those results.
7. **Media library search and tags**: Add folders, tags, search, and safe reuse checks to the uploaded media library so teams can find assets fast.
8. **Provider parity and clear status**: Give TikTok, YouTube, and Facebook the same scheduling, failure details, and retry controls that Instagram has, or hide them behind a clear beta label.
