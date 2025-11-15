# CLAUDE.md - Cobalt Codebase Guide for AI Assistants

> Last updated: 2025-11-15
> Repository: imputnet/cobalt
> Purpose: Guide for AI assistants working with the cobalt codebase

## Table of Contents
- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Tech Stack](#tech-stack)
- [Development Workflows](#development-workflows)
- [Code Conventions](#code-conventions)
- [Testing](#testing)
- [Git Workflow](#git-workflow)
- [Common Tasks](#common-tasks)
- [Service Implementation Guide](#service-implementation-guide)
- [Important Locations](#important-locations)
- [Best Practices](#best-practices)

---

## Project Overview

**cobalt** is a media downloader that helps users save content from social media and video platforms. The project emphasizes:
- User-friendliness (no ads, trackers, or paywalls)
- Efficiency (direct downloads via proxy/stream)
- Ethics (downloads only free, publicly accessible content)
- Privacy (no caching, works like a proxy)

### Monorepo Structure
This is a **pnpm workspace** monorepo containing:
- **api/** - Express.js backend for media processing (AGPL-3.0)
- **web/** - SvelteKit frontend static web app (CC-BY-NC-SA-4.0)
- **packages/** - Shared npm packages (MIT/AGPL-3.0)
- **docs/** - Documentation for deployment and API usage

### Current Version
- API: v11.4.3
- Web: v11.3
- Node.js: 18+ (API), 20+ (web)
- pnpm: >=9

---

## Repository Structure

```
cobalt/
├── api/                           # Express.js API backend (JavaScript)
│   ├── src/
│   │   ├── cobalt.js             # Main entry point
│   │   ├── config.js             # Configuration management
│   │   ├── core/                 # Core API logic (api.js, env.js, itunnel.js)
│   │   ├── processing/           # Request processing pipeline
│   │   │   ├── services/         # 22 media platform handlers (bilibili, youtube, etc.)
│   │   │   ├── cookie/           # Cookie management per service
│   │   │   ├── helpers/          # Service helper utilities
│   │   │   ├── request.js        # Main request handler
│   │   │   ├── schema.js         # Zod validation schema for API requests
│   │   │   └── service-alias.js  # Service name/URL mapping
│   │   ├── stream/               # Streaming and proxy logic
│   │   │   ├── ffmpeg.js         # FFmpeg processing
│   │   │   ├── internal.js       # Internal file streaming
│   │   │   ├── manage.js         # Stream lifecycle management
│   │   │   └── proxy.js          # External URL proxying
│   │   ├── security/             # Security utilities
│   │   ├── store/                # Data storage and caching
│   │   ├── misc/                 # Miscellaneous utilities
│   │   └── util/                 # Testing utilities
│   │       └── tests/            # JSON test fixtures per service
│   ├── package.json              # API dependencies
│   └── README.md
│
├── web/                           # SvelteKit frontend (TypeScript + Svelte)
│   ├── src/
│   │   ├── app.html              # HTML template
│   │   ├── app.css               # Global styles
│   │   ├── components/           # Svelte components (14 subdirectories)
│   │   ├── lib/                  # Core libraries
│   │   │   ├── api/              # API client code
│   │   │   ├── i18n/             # Internationalization setup
│   │   │   ├── settings/         # User settings management
│   │   │   ├── state/            # Application state management
│   │   │   ├── storage/          # Local storage utilities
│   │   │   └── task-manager/     # Download task queue
│   │   ├── routes/               # SvelteKit file-based routes
│   │   │   ├── about/
│   │   │   ├── donate/
│   │   │   ├── remux/
│   │   │   ├── settings/
│   │   │   └── +page.svelte      # Homepage
│   │   └── fonts/                # Custom fonts
│   ├── static/                   # Static assets (images, icons)
│   ├── i18n/                     # Translation files (multi-language)
│   ├── changelogs/               # Version changelog markdown files
│   ├── svelte.config.js          # SvelteKit configuration
│   ├── vite.config.ts            # Vite build configuration
│   ├── tsconfig.json             # TypeScript configuration
│   ├── eslint.config.js          # Modern flat config ESLint
│   ├── package.json              # Web dependencies
│   └── README.md
│
├── packages/                      # Shared packages
│   ├── api-client/               # @imput/cobalt-client (WIP API client library)
│   └── version-info/             # @imput/version-info (version utilities)
│
├── docs/                          # Documentation
│   ├── run-an-instance.md        # Deployment guide
│   ├── protect-an-instance.md    # Security hardening
│   ├── api-env-variables.md      # Environment variable reference
│   └── api.md                    # API specification
│
├── .github/
│   ├── workflows/                # CI/CD pipelines
│   │   ├── test.yml              # Test automation
│   │   ├── docker.yml            # Docker builds for releases
│   │   ├── codeql.yml            # Security scanning
│   │   └── test-services.yml     # Service integration tests
│   └── test.sh                   # Test runner script
│
├── Dockerfile                     # Multi-stage Docker build
├── pnpm-workspace.yaml           # Workspace configuration
├── pnpm-lock.yaml                # Dependency lockfile
├── package.json                  # Root package (pnpm version)
├── README.md                     # Project README
├── CONTRIBUTING.md               # Contribution guidelines
└── LICENSE                       # AGPL-3.0 license
```

---

## Tech Stack

### API Backend (`api/`)
- **Runtime**: Node.js 18+ with ES6 modules (`"type": "module"`)
- **Framework**: Express.js 4.21.2
- **Language**: Vanilla JavaScript (no TypeScript)
- **Schema Validation**: Zod
- **HTTP Client**: Undici (async fetch)
- **Media Processing**: FFmpeg (ffmpeg-static)
- **Rate Limiting**: express-rate-limit (optional Redis support)
- **YouTube Support**: youtubei.js 15.0.1
- **Testing**: Custom test framework (`src/util/test.js`)

**Key Dependencies**:
```json
{
  "express": "4.21.2",
  "undici": "^7.3.0",
  "zod": "^3.23.8",
  "ffmpeg-static": "^5.2.0",
  "youtubei.js": "^15.0.1",
  "express-rate-limit": "^7.4.1",
  "dotenv": "^16.4.7",
  "nanoid": "^5.0.9",
  "hls-parser": "^0.11.1"
}
```

### Web Frontend (`web/`)
- **Runtime**: Node.js 20+ (development)
- **Framework**: SvelteKit 2.20.7 + Svelte 5.0.0
- **Language**: TypeScript 5.5.0 + Svelte
- **Build Tool**: Vite 5.4.4
- **Deployment**: Static site generation (adapter-static)
- **i18n**: sveltekit-i18n
- **Icons**: Tabler Icons 3.6.0
- **Browser FFmpeg**: libav.js (for local remuxing)
- **Bot Protection**: Cloudflare Turnstile (optional)
- **Analytics**: Plausible (optional)

**Key Dependencies**:
```json
{
  "@sveltejs/kit": "^2.20.7",
  "svelte": "^5.0.0",
  "vite": "^5.4.4",
  "typescript": "^5.5.0",
  "sveltekit-i18n": "^2.4.2",
  "@tabler/icons-svelte": "^3.6.0",
  "mdsvex": "^0.12.3",
  "libav.js": "4.11.0-3.2.2"
}
```

### Supported Services (22 Total)
bilibili, bluesky, dailymotion, facebook, instagram, loom, newgrounds, ok.ru, pinterest, reddit, rutube, snapchat, soundcloud, streamable, tiktok, tumblr, twitch, twitter/x, vimeo, vk, xiaohongshu, youtube

---

## Development Workflows

### Initial Setup
```bash
# Clone repository
git clone https://github.com/imputnet/cobalt.git
cd cobalt

# Install dependencies (monorepo-wide)
pnpm install

# Verify pnpm version
pnpm --version  # Should be >=9
```

### API Development
```bash
# Navigate to API directory
cd api

# Create .env file (see docs/api-env-variables.md)
cp .env.example .env

# Start development server
pnpm start
# Server runs on port 9000 by default

# Run tests
pnpm test
# Tests run against real services using JSON fixtures in src/util/tests/

# Generate JWT secret (if needed)
pnpm token:jwt
```

### Web Development
```bash
# Navigate to web directory
cd web

# Set required environment variable
export WEB_DEFAULT_API="http://localhost:9000"

# Start development server (hot reload)
pnpm dev
# Server runs on http://localhost:5173

# Type check
pnpm check

# Type check with watch mode
pnpm check:watch

# Build for production
pnpm build
# Output in build/ directory

# Preview production build
pnpm preview
```

### Docker Development
```bash
# Build Docker image
docker build -t cobalt-api .

# Run container
docker run -p 9000:9000 cobalt-api

# Use docker-compose (recommended)
docker-compose up
```

### Monorepo Commands
```bash
# Install all dependencies
pnpm install

# Run command in specific workspace
pnpm --prefix api start
pnpm --prefix web build

# Update dependencies
pnpm update -r  # Recursive across workspaces
```

---

## Code Conventions

### General Guidelines
1. **Lowercase everything**: cobalt uses informal, lowercase style in UI/docs
2. **No emojis in code**: Only in documentation/UI when appropriate
3. **ES6 modules**: Use `import/export`, not `require()`
4. **Async/await**: Prefer over callbacks/raw promises

### API Code Style (JavaScript)
```javascript
// File: api/src/processing/services/example.js

// Imports at top (ES6 modules)
import { genericUserAgent } from "../../config.js";
import { createStream } from "../../stream/manage.js";

// Constants in UPPER_SNAKE_CASE
const API_ENDPOINT = 'https://example.com/api';

// Functions are camelCase
const fetchVideoData = async (dispatcher, videoId) => {
    const response = await fetch(API_ENDPOINT, {
        headers: {
            "user-agent": genericUserAgent
        },
        dispatcher
    });

    return response.json();
}

// Main export function (default export)
export default async function(obj) {
    const { url, dispatcher } = obj;

    // Validation
    if (!url) {
        return { error: 'fetch.empty' };
    }

    // Processing logic
    const data = await fetchVideoData(dispatcher, videoId);

    // Return standardized response
    return {
        urls: data.url,
        filename: data.title,
        // ... other fields
    };
}
```

**API Conventions**:
- Service handlers in `api/src/processing/services/` export default async function
- Use `dispatcher` parameter for fetch requests (connection pooling)
- Return standardized response objects: `{ urls, filename, audioFilename }` or `{ error }`
- Error codes follow pattern: `error.<category>.<specific>`
- Always include user-agent headers
- Handle edge cases (private videos, geo-restrictions, etc.)

### Web Code Style (TypeScript + Svelte)
```typescript
// TypeScript file: web/src/lib/types/example.ts
export interface DownloadOptions {
    url: string;
    quality: 'max' | '1080' | '720';
    audioOnly?: boolean;
}

// Type guards
export const isValidQuality = (q: string): q is DownloadOptions['quality'] => {
    return ['max', '1080', '720'].includes(q);
}
```

```svelte
<!-- Svelte component: web/src/components/example/Example.svelte -->
<script lang="ts">
    import { onMount } from 'svelte';

    // Props with types
    interface Props {
        title: string;
        count?: number;
    }

    let { title, count = 0 }: Props = $props();

    // Reactive state
    let isLoading = $state(false);

    // Derived state
    let displayTitle = $derived(title.toUpperCase());

    // Functions
    const handleClick = () => {
        isLoading = true;
        // ... async work
    };

    onMount(() => {
        // Initialization
    });
</script>

<style>
    /* Component-scoped styles */
    .container {
        /* Use CSS custom properties for theming */
        color: var(--primary-color);
    }
</style>

<div class="container">
    <h1>{displayTitle}</h1>
    <button onclick={handleClick}>
        Click me ({count})
    </button>
</div>
```

**Web Conventions**:
- Use Svelte 5 runes: `$state`, `$derived`, `$props`, `$effect`
- Component files in PascalCase: `DownloadButton.svelte`
- Library files in kebab-case: `download-manager.ts`
- Use TypeScript for type safety
- Keep components small and focused
- Use SvelteKit's file-based routing
- i18n keys follow pattern: `section.subsection.key`

### Naming Conventions

| Type | Convention | Example |
|------|-----------|---------|
| Variables | camelCase | `videoUrl`, `isLoading` |
| Constants | UPPER_SNAKE_CASE | `API_ENDPOINT`, `MAX_RETRIES` |
| Functions | camelCase | `fetchData()`, `processVideo()` |
| Classes | PascalCase | `StreamManager`, `CookieHandler` |
| Files (API) | lowercase | `twitter.js`, `stream.js` |
| Files (Web) | kebab-case | `download-button.svelte`, `api-client.ts` |
| Components | PascalCase | `DownloadButton.svelte` |
| Directories | lowercase | `services/`, `components/` |
| Env vars | UPPER_SNAKE_CASE | `API_PORT`, `WEB_DEFAULT_API` |

---

## Testing

### API Testing
Tests use a custom framework in `api/src/util/test.js`.

**Test Structure**:
```javascript
// api/src/util/tests/twitter.json
{
    "name": "twitter video",
    "url": "https://twitter.com/username/status/1234567890",
    "params": {
        "videoQuality": "1080"
    },
    "expected": {
        "code": 200,
        "status": "tunnel"
    }
}
```

**Running Tests**:
```bash
cd api
pnpm test

# Test specific service
pnpm test -- --service twitter

# Skip "finnicky" services (prone to external failures)
pnpm test -- --skip-finnicky
```

**Adding Tests**:
1. Create/update JSON fixture in `api/src/util/tests/{service}.json`
2. Include test URLs that are publicly accessible
3. Define expected response structure
4. Mark tests as "finnicky" if service is unreliable

### Web Testing
```bash
cd web

# Type checking
pnpm check

# Linting
pnpm lint

# Build test (ensures no TypeScript errors)
pnpm build
```

**CI/CD Tests** (`.github/workflows/test.yml`):
1. Lockfile verification
2. Web sanity check (type check + build)
3. API sanity check (start server, POST request, stream validation)
4. Service-specific integration tests

---

## Git Workflow

### Commit Message Format
cobalt uses a **conventional commits**-like format:

```
scope: brief description

Optional longer explanation of what changed and why.
```

**Examples**:
```
api/twitter: use newer graphql endpoint, refactor
web/settings: add option for audio bitrate selection
api/stream: fix object not being handled properly
packages/version-info: initial implementation
docs: update run-an-instance guide
```

**Scope Patterns**:
- `api/service-name`: Changes to specific service (e.g., `api/youtube`)
- `api/stream`: Streaming logic
- `api/processing`: Request processing
- `web/component-name`: UI components
- `web/routes`: Route changes
- `packages/name`: Shared packages
- `docs`: Documentation
- Top-level files: `docker`, `ci`, `deps`

### Branch Management
- **Main branch**: `current` (not `main` or `master`)
- **Development**: Create feature branches from `current`
- **Rebasing**: Prefer rebase over merge to keep history clean
- **Force push**: Use `git push --force-with-lease` after rebase/amend

### Updating Your Branch
```bash
# DON'T do this (creates merge commits):
git merge current

# DO this instead (clean history):
git fetch origin
git rebase origin/current

# If conflicts, resolve and continue:
git add .
git rebase --continue

# Force push (safely)
git push --force-with-lease
```

### Amending Commits
```bash
# Fix the last commit
git add <files>
git commit --amend

# Fix an older commit
git commit --fixup=<commit-hash>
git rebase -i current --autosquash

# Force push after amending
git push --force-with-lease
```

### Pull Request Guidelines
1. **Title**: Follow commit message format (`scope: description`)
2. **Description**: Explain what changed and why
3. **Clean history**: Squash/fixup commits before merging
4. **Tests**: Ensure CI passes
5. **Base branch**: Usually `current`

---

## Common Tasks

### Adding a New Service

1. **Create service file**: `api/src/processing/services/newservice.js`
```javascript
export default async function(obj) {
    const { url, dispatcher } = obj;

    // Extract video ID from URL
    const videoId = extractId(url);
    if (!videoId) {
        return { error: 'fetch.invalid_url' };
    }

    // Fetch video data
    const data = await fetchVideoData(dispatcher, videoId);
    if (!data) {
        return { error: 'fetch.empty' };
    }

    // Return standardized response
    return {
        urls: data.videoUrl,
        filename: data.title,
        audioFilename: data.audioUrl  // Optional
    };
}
```

2. **Add URL pattern**: Update `api/src/processing/service-alias.js`
```javascript
export const aliasURL = (url) => ({
    // ... existing services
    "newservice": {
        alias: "newservice.com",
        patterns: ["video/:id", "watch/:id"]
    }
});
```

3. **Add tests**: Create `api/src/util/tests/newservice.json`
```json
{
    "name": "basic video",
    "url": "https://newservice.com/video/123",
    "params": {},
    "expected": {
        "code": 200,
        "status": "tunnel"
    }
}
```

4. **Update documentation**: Add to `api/README.md` service table

### Updating Dependencies
```bash
# Check outdated packages
pnpm outdated -r

# Update all dependencies
pnpm update -r

# Update specific package
pnpm update <package-name> --workspace <workspace-name>

# Update lockfile only
pnpm install --lockfile-only
```

### Adding a Translation
1. Visit https://i18n.imput.net
2. Select language and component
3. Submit translations for review
4. Maintainers will approve and merge

### Debugging API Requests
```bash
# Start API with verbose logging
API_LOG_LEVEL=debug pnpm start

# Test endpoint with curl
curl -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"url": "https://youtube.com/watch?v=..."}'

# Check stream tunnels
curl -v http://localhost:9000/tunnel?id=<tunnel-id>
```

### Building Docker Images
```bash
# Build locally
docker build -t cobalt-api .

# Multi-platform build (requires buildx)
docker buildx build --platform linux/amd64,linux/arm64 -t cobalt-api .

# Tag and push to registry
docker tag cobalt-api ghcr.io/imputnet/cobalt:latest
docker push ghcr.io/imputnet/cobalt:latest
```

---

## Service Implementation Guide

### Service Handler Structure
Every service in `api/src/processing/services/` follows this pattern:

```javascript
// 1. Imports
import { genericUserAgent } from "../../config.js";
import { createStream } from "../../stream/manage.js";

// 2. Constants (API endpoints, headers, etc.)
const API_ENDPOINT = 'https://api.example.com/v1';
const DEFAULT_HEADERS = {
    "user-agent": genericUserAgent
};

// 3. Helper functions
const extractVideoId = (url) => {
    // Parse URL and return video ID
};

const fetchMetadata = async (dispatcher, videoId) => {
    // Fetch video metadata from API
};

// 4. Main export (default function)
export default async function(obj) {
    // Destructure input object
    const { url, youtubeVideoCodec, dispatcher } = obj;

    // Validate and extract data
    const videoId = extractVideoId(url);
    if (!videoId) {
        return { error: 'fetch.invalid_url' };
    }

    // Fetch metadata/video data
    const metadata = await fetchMetadata(dispatcher, videoId);
    if (!metadata) {
        return { error: 'fetch.empty' };
    }

    // Process and return response
    return {
        urls: metadata.videoUrl,           // Required: download URL(s)
        filename: metadata.title,          // Required: filename
        audioFilename: metadata.audioUrl,  // Optional: separate audio
        // Additional fields as needed
    };
}
```

### Response Formats

**Success - Direct URL**:
```javascript
return {
    urls: "https://video.example.com/file.mp4",
    filename: "video_title.mp4"
};
```

**Success - Picker (Multiple Items)**:
```javascript
return {
    picker: [
        {
            type: "photo",
            url: "https://example.com/photo1.jpg",
            thumb: "https://example.com/thumb1.jpg"
        },
        {
            type: "video",
            url: "https://example.com/video.mp4",
            thumb: "https://example.com/thumb2.jpg"
        }
    ]
};
```

**Success - Tunnel (Requires Proxying)**:
```javascript
return {
    urls: "https://protected.example.com/video.mp4",
    filename: "video.mp4",
    isM3U8: true,  // If HLS stream
    fileMetadata: {
        title: "Video Title",
        artist: "Creator Name"
    }
};
```

**Error**:
```javascript
return {
    error: 'fetch.empty'  // Error code from processing/schema.js
};
```

### Common Error Codes
- `fetch.empty`: No video found
- `fetch.invalid_url`: URL parsing failed
- `fetch.rate`: Rate limited by service
- `link.unsupported`: Feature not supported
- `content.video.unavailable`: Video is private/deleted
- `content.video.live`: Live streams not supported

### Cookie Management
For services requiring authentication:

```javascript
import { getCookie, updateCookie } from "../cookie/manager.js";

export default async function(obj) {
    const { url, dispatcher } = obj;

    // Get stored cookie
    let cookie = getCookie('servicename');

    // Make authenticated request
    const response = await fetch(API_ENDPOINT, {
        headers: {
            "cookie": cookie || ""
        },
        dispatcher
    });

    // Update cookie if changed
    const newCookie = response.headers.get('set-cookie');
    if (newCookie) {
        updateCookie('servicename', newCookie);
    }

    // ... process response
}
```

### FFmpeg Stream Creation
For muxing/remuxing:

```javascript
import { createStream } from "../../stream/manage.js";

export default async function(obj) {
    // ... fetch video and audio URLs

    return {
        type: 'mux',
        urls: [videoUrl, audioUrl],
        filename: `${title}.mp4`,
        metadata: {
            title: title,
            artist: artist
        }
    };
}
```

---

## Important Locations

### API Key Files
| File | Purpose |
|------|---------|
| `api/src/cobalt.js` | Main entry point, Express app setup |
| `api/src/core/api.js` | API route handlers (/api, /tunnel) |
| `api/src/processing/request.js` | Main request processor |
| `api/src/processing/schema.js` | Zod schema for API validation |
| `api/src/processing/service-alias.js` | URL pattern matching |
| `api/src/stream/manage.js` | Stream lifecycle management |
| `api/src/stream/ffmpeg.js` | FFmpeg processing logic |
| `api/src/config.js` | Configuration constants |

### Web Key Files
| File | Purpose |
|------|---------|
| `web/src/routes/+page.svelte` | Homepage (main download interface) |
| `web/src/lib/api/api.ts` | API client functions |
| `web/src/lib/settings/` | User settings management |
| `web/src/lib/state/` | Application state (downloads, etc.) |
| `web/svelte.config.js` | SvelteKit configuration |
| `web/vite.config.ts` | Vite build configuration |
| `web/src/components/buttons/DownloadButton.svelte` | Main download button |

### Configuration Files
| File | Purpose |
|------|---------|
| `pnpm-workspace.yaml` | Workspace package definitions |
| `Dockerfile` | Multi-stage API container build |
| `.github/workflows/test.yml` | CI test pipeline |
| `docs/api-env-variables.md` | Environment variable reference |
| `api/.env` | API environment variables (local) |

---

## Best Practices

### For AI Assistants Working on Cobalt

#### DO:
✅ **Read existing service implementations** before creating new ones
✅ **Follow the established code style** (lowercase, camelCase, etc.)
✅ **Use conventional commit messages** with proper scope
✅ **Test changes locally** before committing
✅ **Update documentation** when adding features
✅ **Handle errors gracefully** with appropriate error codes
✅ **Use TypeScript in web**, vanilla JS in API
✅ **Respect licenses** (AGPL-3.0 for API, CC-BY-NC-SA-4.0 for web)
✅ **Keep commits atomic** (one logical change per commit)
✅ **Rebase instead of merge** to keep history clean

#### DON'T:
❌ **Don't add features for paid/DRM content** (ethics violation)
❌ **Don't cache user content** (privacy violation)
❌ **Don't use formal language** in UI (informal style)
❌ **Don't create merge commits** (rebase instead)
❌ **Don't commit secrets** (.env files, API keys)
❌ **Don't bypass rate limits** maliciously
❌ **Don't modify branding** without permission
❌ **Don't push to `main`** (base branch is `current`)
❌ **Don't skip tests** in CI
❌ **Don't use TypeScript in API** (JavaScript only)

### Code Quality Checklist
Before committing changes:

- [ ] Code follows style conventions
- [ ] All tests pass (`pnpm test`)
- [ ] TypeScript types are correct (`pnpm check` in web/)
- [ ] No console.log/debug statements left behind
- [ ] Error handling is comprehensive
- [ ] Documentation is updated
- [ ] Commit message is descriptive
- [ ] Changes are rebased on latest `current`

### Performance Considerations
- Use `dispatcher` for fetch requests (connection pooling)
- Avoid unnecessary FFmpeg processing (check if needed first)
- Cache expensive computations (guest tokens, etc.)
- Use streaming for large files
- Implement proper rate limiting
- Clean up resources (streams, temp files)

### Security Considerations
- Validate all user inputs (Zod schema)
- Sanitize filenames (prevent path traversal)
- Don't expose internal errors to users
- Use HTTPS for all external requests
- Implement rate limiting on all endpoints
- Never log sensitive data (tokens, cookies)
- Follow OWASP best practices

---

## Environment Variables

### API Environment Variables (prefix: `API_`)
See `docs/api-env-variables.md` for full reference.

**Required**:
- None (API works with defaults)

**Optional**:
- `API_PORT`: Server port (default: 9000)
- `API_URL`: Public API URL for tunnels
- `API_NAME`: Instance name
- `TURNSTILE_SECRET`: Cloudflare Turnstile secret
- `JWT_SECRET`: JWT signing secret
- `REDIS_URL`: Redis connection string
- `COOKIE_PATH`: Cookie storage path

### Web Environment Variables (prefix: `WEB_`)

**Required**:
- `WEB_DEFAULT_API`: API endpoint URL (e.g., `https://api.cobalt.tools/`)

**Optional**:
- `WEB_HOST`: Domain for meta tags (e.g., `cobalt.tools`)
- `WEB_PLAUSIBLE_HOST`: Plausible analytics endpoint
- `ENABLE_DEPRECATED_YOUTUBE_HLS`: Enable YouTube HLS option

---

## Deployment

### Docker Deployment (Recommended)
```bash
# Using docker-compose (see docs/run-an-instance.md)
docker-compose up -d

# Or using docker run
docker run -p 9000:9000 \
  -e API_URL=https://api.example.com \
  ghcr.io/imputnet/cobalt:latest
```

### Manual Deployment

**API**:
```bash
cd api
pnpm install --prod
API_PORT=9000 node src/cobalt.js
```

**Web**:
```bash
cd web
WEB_DEFAULT_API=https://api.example.com pnpm build
# Serve build/ directory with any static host (nginx, caddy, etc.)
```

### Production Checklist
- [ ] Set `API_URL` to public domain
- [ ] Configure rate limiting (API keys or Turnstile)
- [ ] Set up reverse proxy (nginx/caddy)
- [ ] Enable HTTPS with valid certificate
- [ ] Configure CORS if needed
- [ ] Set up monitoring/logging
- [ ] Regular backups of API keys (if using)
- [ ] Keep dependencies updated

---

## Resources

### Documentation
- [API Documentation](docs/api.md) - API specification and usage
- [Run an Instance](docs/run-an-instance.md) - Deployment guide
- [Protect an Instance](docs/protect-an-instance.md) - Security hardening
- [Environment Variables](docs/api-env-variables.md) - Configuration reference
- [Contributing Guide](CONTRIBUTING.md) - Contribution guidelines

### External Links
- **Repository**: https://github.com/imputnet/cobalt
- **Official Instance**: https://cobalt.tools
- **Discord**: https://discord.gg/pQPt8HBUPu
- **i18n Platform**: https://i18n.imput.net
- **Issue Tracker**: https://github.com/imputnet/cobalt/issues

### Key Dependencies Docs
- Express.js: https://expressjs.com/
- SvelteKit: https://kit.svelte.dev/
- Vite: https://vitejs.dev/
- Zod: https://zod.dev/
- FFmpeg: https://ffmpeg.org/documentation.html
- Undici: https://undici.nodejs.org/

---

## Troubleshooting

### Common Issues

**API won't start**:
- Check Node.js version (18+)
- Verify pnpm version (9+)
- Check port 9000 is available
- Review `.env` file syntax

**Service tests failing**:
- Service may have changed API (update implementation)
- Test URL may be deleted (update test fixture)
- Service may be geo-restricted (mark as finnicky)
- Rate limited (wait or use different test URLs)

**Web build fails**:
- Ensure `WEB_DEFAULT_API` is set
- Run `pnpm check` to find TypeScript errors
- Clear `.svelte-kit` cache and rebuild
- Check Vite config for syntax errors

**Docker build fails**:
- Ensure pnpm version matches (9.6.0)
- Check Dockerfile base image availability
- Verify network connectivity for package downloads
- Check disk space

---

**Last Updated**: 2025-11-15
**Version**: 1.0.0
**Maintainer**: imputnet team

For questions or issues with this guide, please open an issue on GitHub.
