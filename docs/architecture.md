
# AI Shorts Factory

## 1. Project Goal
Build an automated AI-powered video production system for YouTube Shorts, TikTok, and Instagram Reels.

The system should generate original short-form animated videos and manage their publishing workflow.

## 2. Core Workflow
1. Generate content ideas.
2. Select and evaluate promising topics.
3. Write scripts and scene descriptions.
4. Generate voiceovers.
5. Generate animated video scenes.
6. Assemble scenes, audio, and subtitles.
7. Generate titles, descriptions, and hashtags.
8. Review and approve videos.
9. Publish videos.
10. Collect analytics and improve future content.

## 3. Technology Stack
- Supabase: database and storage.
- n8n: workflow automation.
- OpenAI API: ideas, scripts, and content planning.
- ElevenLabs: AI voice generation.
- AI video generation API: animated scenes.
- FFmpeg: video assembly.
- YouTube Data API: publishing.

## 4. Initial Platform
YouTube Shorts.

TikTok and Instagram Reels will be added after the first publishing workflow works reliably.

## 5. Database
Supabase project: ai-shorts-factory.

Existing tables:
- channels
- content_ideas
- videos
- publications
- platform_analytics

Row Level Security is enabled. Database access policies must be configured before client access is enabled.

## 6. Operating Principles
- Original content, not mass-produced duplicates.
- Human review before publishing during the initial phase.
- Track generation costs and publishing status.
- Never expose API secrets in frontend code or GitHub.
- Automate gradually and test each workflow.

## 7. Development Approach
Build and test one working workflow at a time.

First milestone: generate one complete video and save it to Supabase Storage.
