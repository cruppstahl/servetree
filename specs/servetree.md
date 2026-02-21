# Servetree Specification

A file-based content management system that serves a file tree as a dynamic website.

**Version:** 1.0  
**Last Updated:** 2026-02-16

---

## Table of Contents

1. [Overview and Goals](#1-overview-and-goals)
2. [System Architecture](#2-system-architecture)
3. [File Tree Structure](#3-file-tree-structure)
4. [Configuration](#4-configuration)
5. [Core Components](#5-core-components)
6. [Data Models](#6-data-models)
7. [Content Processing Pipeline](#7-content-processing-pipeline)
8. [Plugin System](#8-plugin-system)
9. [Theme System](#9-theme-system)
10. [Authentication and Authorization](#10-authentication-and-authorization)
11. [External System Integration](#11-external-system-integration)
12. [HTTP API and Endpoints](#12-http-api-and-endpoints)
13. [Caching Strategy](#13-caching-strategy)
14. [File Watching and Hot Reload](#14-file-watching-and-hot-reload)
15. [Command Line Interface](#15-command-line-interface)
16. [Logging and Monitoring](#16-logging-and-monitoring)
17. [Deployment](#17-deployment)
18. [Testing Strategy](#18-testing-strategy)
19. [Performance Considerations](#19-performance-considerations)
20. [Security Considerations](#20-security-considerations)

---

## 1. Overview and Goals

### 1.1 Problem Statement

Traditional content management systems (e.g., WordPress) require constant attention and maintenance. Their design using database services causes limitations for performance and scalability, and introduces potential security threats: they need to be secured, protected against SQL injection and other attacks, user access needs to be managed, servers need to be monitored and kept up to date.

In contrast, a file-based CMS avoids those problems by eliminating the database. The file-based structure can be stored in git, which allows four-eyes reviews when updating content. It allows keeping track of a history, content can be edited even without a stable internet connection ("local first"), and users can use the editors that they are most familiar with.

Servetree is implemented as an open source project to demonstrate those benefits - a very lightweight yet powerful CMS that allows authors and creators to fully "own" their data and benefit from the advantages of a file-based system.

### 1.2 Why File-Based

Servetree is file-based for several reasons:

- **Version Control Integration.** Managing content in a version control system (e.g., git) allows collaboration between multiple writers, rolling back to previous versions, decentralized backups, and review flows.
- **Deployment Simplicity.** Servetree is a single binary executable. No database setup is required.
- **Content Portability.** The content tree contains commonly used file formats (HTML, Markdown). Writers can use a variety of free tools or scripting languages to automate their workflows.
- **Writer Experience.** Writers who are already familiar with git workflows can use tools and editors they know.
- **Performance.** Static files can be cached in memory, allowing very fast serving.
- **Backup and Recovery.** Backups are only necessary for the file tree, and when using version control, are usually already handled.
- **Secure by Design.** By avoiding databases, many potential security risks are eliminated.

### 1.3 Design Principles

**Local First.** Editing local files gives the ultimate performance experience for writers. No lag or latency, and flawless editing even with a poor internet connection. Data is secured and privacy is guaranteed by default.

**Open Standards.** Servetree supports file formats that use open standards (HTML and Markdown), supported by many tools and editors.

**Simplicity over Features.** Do fewer things, but do them well. Functionality can be extended through plugins, but the core system remains slim and sleek.

**Testability.** The design of features and architecture is optimized for testability, to guarantee high confidence in the generated code.

**Performance.** Static files without database queries allow the use of modest hardware to serve many visitors.

**Extensibility.** Plugin and theme systems allow developers to extend functionality without modifying core code.

**File-Based Management.** All author and developer actions are performed by editing files in the content tree. No authentication required, no admin endpoints, no API-based configuration. This prevents security risks (like cache DOS attacks) and ensures all changes can be version-controlled. Plugin enable/disable, theme activation, and all configuration is done by editing `/config/site.yaml`.

### 1.4 Use Cases

Servetree can be extended freely by creating plugins, and the layout can be adjusted by installing themes. It can therefore cover many use cases:

**Static Webpages.** Personal business cards, portfolios, landing pages.

**Personal Blogs.** With support for tagging, filtering, searching.

**Technical Documentation.** Content can be supplied by engineers and audited in git by technical writers before publication. Multiple versions are supported.

**Personal Knowledge Management Systems (PKMS).** A large set of nested markdown files accessed with dynamic search and tags.

**Online Magazines and Newsletters.** With or without paywall. Paywalls are implemented through plugins, but authorization is implemented in the core.

**Publishers.** With or without walled member areas. Authorization verification is implemented in core; authorization itself (e.g., OAuth 2.0) is implemented in a plugin.

**Small Vendors of Digital Goods.** Examples are sports coaches who sell workouts (as downloadable content or videos). Visitors can only access those goods after paying a one-time fee or subscription.

**Businesses.** Often a combination of the other use cases.

### 1.5 System Actors

**Content Authors.** Create and manage content files, organize content structure, configure metadata, manage themes, and control access to paywalled content.

**Website Visitors.** Browse and consume published content, authenticate for premium content, search and filter content.

**Plugin Developers.** Create plugins to extend functionality, develop themes for custom layouts, publish plugins to the community.

---

## 2. System Architecture

### 2.1 C4 Context Diagram

The system has the following external interactions:

**Actors:**
- Content Author - Writes and updates content files on the file system
- Website Visitor - Requests pages via HTTPS and consumes content
- Plugin Developer - Develops and installs plugins to extend functionality

**External Systems:**
- Authentication Provider (optional) - Provides authentication and authorization for paywalled content
- Content Delivery Network (optional) - Serves static assets with low latency globally
- Media Hosting Service (optional) - Hosts and streams video and large multimedia files

### 2.2 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        HTTP Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Router     │  │ Middleware   │  │   Handlers   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                     Core Services                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Content    │  │   Template   │  │     Cache    │     │
│  │   Loader     │  │   Engine     │  │    Manager   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │    Theme     │  │    Plugin    │  │     Auth     │     │
│  │   Manager    │  │   Manager    │  │   Manager    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                   File System Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │     File     │  │     File     │  │  Config      │     │
│  │    Watcher   │  │    Reader    │  │  Loader      │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                              │
                    ┌──────────────────┐
                    │   File System    │
                    └──────────────────┘
```

### 2.3 Component Responsibilities

**HTTP Layer**
- Router: Maps URL paths to handlers
- Middleware: Authentication, logging, CORS, compression
- Handlers: Process requests and generate responses

**Core Services**
- Content Loader: Reads and parses files from the file tree
- Template Engine: Processes Go templates in Markdown/HTML
- Cache Manager: Manages in-memory and disk caching
- Theme Manager: Loads and applies themes
- Plugin Manager: Loads, initializes, and manages plugins
- Auth Manager: Handles authentication and authorization

**File System Layer**
- File Watcher: Monitors file changes for hot reload
- File Reader: Reads file contents with buffering
- Config Loader: Parses YAML configuration files

---

## 3. File Tree Structure

### 3.1 Standard Directory Layout

Each Servetree instance requires the following file tree structure:

```
/
├── assets/                    # Static files (CSS, JS, images, fonts)
│   ├── favicon.ico
│   ├── site.css
│   └── scripts/
│       └── main.js
│
├── config/                    # Configuration files (YAML format)
│   ├── site.yaml             # Server, branding, plugins configuration
│   ├── navigation.yaml       # Site navigation hierarchy
│   └── auth.yaml             # Authentication configuration (optional)
│
├── content/                   # Content files (Markdown, HTML, images)
│   ├── index.md
│   ├── about.md
│   ├── logo.png
│   ├── posts/
│   │   ├── metadata.yaml     # Directory-specific metadata (optional)
│   │   ├── post1.md
│   │   ├── post1-banner.jpg
│   │   └── post2.html
│   └── docs/
│       ├── getting-started.md
│       └── api-reference.md
│
├── themes/                    # Theme directories
│   ├── default/
│   │   ├── theme.yaml        # Theme metadata and configuration
│   │   ├── templates/
│   │   │   ├── header.html
│   │   │   ├── footer.html
│   │   │   ├── page.html
│   │   │   ├── post.html
│   │   │   └── archive.html
│   │   └── assets/
│   │       ├── theme.css
│   │       └── theme.js
│   └── minimal/
│       └── ...
│
└── plugins/                   # Plugin directories
    ├── search/
    │   ├── plugin.yaml       # Plugin metadata
    │   ├── main.go           # Plugin entry point (or JS/Python)
    │   └── templates/
    │       └── search-widget.html
    └── analytics/
        └── ...
```

### 3.2 File Type Handling

**Markdown Files (.md)**
- Can have optional YAML frontmatter
- Processed through Go's `text/template` engine
- Converted to HTML using a Markdown parser (e.g., goldmark)
- Wrapped with theme's header and footer unless disabled

**HTML Files (.html)**
- Can have optional YAML frontmatter
- Processed through Go's `text/template` engine
- Wrapped with theme's header and footer unless disabled

**Static Assets**
- Served as-is with appropriate MIME types
- Cached with ETags and Last-Modified headers
- Can be referenced from CDN in production

**YAML Files (.yaml, .yml)**
- Used for configuration
- Validated against schemas

### 3.3 Special Files

**index.md / index.html**
- Default file for directory requests
- Served when accessing `/path/to/dir/`

**metadata.yaml**
- Directory-level configuration
- Inherits from parent directories
- Overrides site-wide settings

**404.md / 404.html**
- Custom 404 error page
- Falls back to default if not present

---

## 4. Configuration

### 4.1 Site Configuration (/config/site.yaml)

```yaml
# Server settings
server:
  port: 8080                           # HTTP port (default: 8080)
  hostname: example.com                # Hostname for URL generation
  tls:                                 # Optional TLS configuration
    enabled: false
    cert: /path/to/cert.pem
    key: /path/to/key.pem
  read_timeout: 30s                    # Request read timeout
  write_timeout: 30s                   # Response write timeout
  max_header_bytes: 1048576            # Max header size (1MB)

# Site metadata
site:
  title: My Website                    # Site title
  description: Welcome to my site      # Site description
  language: en                         # Primary language code
  base_url: https://example.com        # Full base URL

# Branding
branding:
  favicon: /assets/favicon.ico         # Path to favicon
  logo: /assets/logo.png               # Path to logo
  css_file: /assets/site.css           # Main CSS file
  
# Active theme
theme:
  name: default                        # Active theme name
  
# Plugins
plugins:
  enabled:
    - search
    - analytics
  config:
    search:
      index_content: true
      min_search_length: 3
    analytics:
      tracking_id: UA-XXXXX-Y

# CDN configuration (optional)
cdn:
  enabled: false
  base_url: https://cdn.example.com
  assets_only: true                    # Only serve assets from CDN

# Media hosting (optional)
media:
  provider: ""                         # e.g., "vimeo", "youtube", "custom"
  base_url: ""                         # Base URL for media service
  
# Authentication (optional)
auth:
  enabled: false
  provider: ""                         # e.g., "oauth2", "jwt"
  config_file: /config/auth.yaml       # Path to auth config
  
# Content settings
content:
  default_author: Anonymous
  date_format: "2006-01-02"
  timezone: UTC
  markdown_extensions:
    - tables
    - fenced_code
    - autolink
```

### 4.2 Navigation Configuration (/config/navigation.yaml)

```yaml
# Main navigation
main:
  - url: /                             # Relative URL
    title: Home                        # Display title
    weight: 1                          # Sort order (lower = first)
    
  - url: /docs
    title: Documentation
    weight: 2
    children:                          # Nested navigation
      - url: /docs/getting-started
        title: Getting Started
        children:
          - url: /docs/getting-started/installation
            title: Installation
          - url: /docs/getting-started/quickstart
            title: Quick Start
      - url: /docs/api
        title: API Reference
        
  - url: /blog
    title: Blog
    weight: 3
    
# Footer navigation
footer:
  - url: /about
    title: About
  - url: /privacy
    title: Privacy Policy
  - url: /terms
    title: Terms of Service
```

### 4.3 File-Level Configuration (YAML Frontmatter)

```yaml
---
# Page metadata
title: Page Title                      # Overrides filename-based title
description: Page description          # Meta description
author: John Doe                       # Content author
date: 2026-02-16                       # Publication date
modified: 2026-02-16                   # Last modified date

# Taxonomy
tags:
  - tutorial
  - golang
categories:
  - development
  
# Access control
access_level: public                   # public | registered | paid
required_role: subscriber              # If access_level != public

# Template settings
layout: post                           # Template layout to use
theme: custom                          # Override active theme
ignore_layout: false                   # Skip header/footer wrapping
css_file: /assets/custom.css           # Override CSS file

# URL settings
slug: custom-url-slug                  # Custom URL slug
redirect_url: /new-location            # Redirect to another URL
canonical_url: https://example.com/canonical  # Canonical URL

# SEO
meta:
  keywords:
    - seo
    - keywords
  og_image: /assets/social-share.jpg   # Open Graph image
  
# Content settings
draft: false                           # Hide from production
featured: true                         # Mark as featured content
weight: 10                             # Sort order

# Custom fields (available in templates)
custom:
  hero_image: /assets/hero.jpg
  reading_time: 5
---

# Content starts here
```

### 4.4 Directory-Level Configuration (metadata.yaml)

```yaml
# Directory metadata
title: Blog Posts                      # Directory title
description: All blog posts            # Directory description

# Default settings for files in this directory
defaults:
  layout: post
  author: Site Team
  access_level: public
  
# Template settings
css_file: /assets/blog.css             # CSS for this directory
template: archive.html                 # Template for directory listing

# Taxonomy
categories:
  - blog
  
# Sort order for listings
sort:
  by: date                             # date | title | weight
  order: desc                          # asc | desc
```

### 4.5 Authentication Configuration (/config/auth.yaml)

```yaml
# Authentication provider configuration
provider: oauth2                       # oauth2 | jwt | custom

# OAuth2 settings
oauth2:
  client_id: YOUR_CLIENT_ID
  client_secret: YOUR_CLIENT_SECRET
  auth_url: https://provider.com/oauth/authorize
  token_url: https://provider.com/oauth/token
  redirect_url: https://example.com/auth/callback
  scopes:
    - openid
    - profile
    - email

# JWT settings
jwt:
  secret: YOUR_JWT_SECRET
  expiration: 24h
  algorithm: HS256

# Session management
session:
  cookie_name: servetree_session
  cookie_secure: true
  cookie_http_only: true
  cookie_same_site: strict
  duration: 24h
  
# Access control
access_control:
  public_paths:                        # Always accessible
    - /
    - /about
    - /assets/*
  protected_paths:                     # Require authentication
    - /admin/*
  paid_paths:                          # Require payment
    - /premium/*
```

---

## 5. Core Components

### 5.1 Content Loader

**Responsibility:** Read files from the file tree, parse frontmatter, and build an in-memory content index.

**Key Functions:**
- `LoadContent(rootPath string) (*ContentIndex, error)` - Load entire content tree
- `LoadFile(path string) (*ContentFile, error)` - Load individual file
- `ParseFrontmatter(content []byte) (map[string]interface{}, []byte, error)` - Extract YAML frontmatter
- `WatchChanges(callback func(event FileEvent))` - Monitor file changes

**Data Structures:**
```go
type ContentFile struct {
    Path         string                 // File path relative to content root
    Type         ContentType            // markdown, html, static
    Frontmatter  map[string]interface{} // Parsed YAML frontmatter
    Content      []byte                 // Raw content
    ModifiedTime time.Time              // Last modification time
    Size         int64                  // File size
}

type ContentIndex struct {
    Files    map[string]*ContentFile    // Path -> ContentFile
    Metadata map[string]*DirMetadata    // Directory metadata
    mu       sync.RWMutex               // Concurrent access protection
}
```

### 5.2 Template Engine

**Responsibility:** Process Go templates with content data, apply template functions, and generate HTML output.

**Key Functions:**
- `RenderMarkdown(content []byte, data interface{}) ([]byte, error)` - Render Markdown to HTML
- `RenderTemplate(tmpl string, data interface{}) ([]byte, error)` - Render Go template
- `ApplyLayout(content []byte, layout Layout) ([]byte, error)` - Wrap content with header/footer

**Template Functions:**
Available in all templates:
- `{{ .Title }}` - Page title
- `{{ .Content }}` - Page content
- `{{ .Author }}` - Content author
- `{{ .Date }}` - Publication date
- `{{ .URL }}` - Page URL
- `{{ .Site.Title }}` - Site title
- `{{ .Site.BaseURL }}` - Site base URL
- `{{ nav "main" }}` - Render navigation
- `{{ plugin "search" }}` - Render plugin component

### 5.3 Cache Manager

**Responsibility:** Cache rendered content, file metadata, and plugin data to improve performance.

**Key Functions:**
- `Get(key string) ([]byte, bool)` - Retrieve cached data
- `Set(key string, data []byte, ttl time.Duration)` - Store data in cache
- `Invalidate(pattern string)` - Invalidate cache entries
- `Clear()` - Clear all cache

**Cache Strategies:**
- **In-Memory Cache:** LRU cache with configurable size
- **Disk Cache:** Optional persistent cache for faster startup
- **Cache Keys:** Based on file path, modified time, and active theme
- **Invalidation:** Automatic on file changes, manual via API

### 5.4 Theme Manager

**Responsibility:** Load themes, manage theme assets, and apply theme templates.

**Key Functions:**
- `LoadTheme(name string) (*Theme, error)` - Load theme by name
- `GetTemplate(name string) (*template.Template, error)` - Get template from active theme
- `ListThemes() []ThemeInfo` - List available themes

**Theme Structure:**
```go
type Theme struct {
    Name        string
    Version     string
    Author      string
    Description string
    Templates   map[string]*template.Template
    Assets      map[string][]byte
    Config      map[string]interface{}
}
```

### 5.5 Plugin Manager

**Responsibility:** Load plugins, initialize plugin hooks, and manage plugin lifecycle.

**Key Functions:**
- `LoadPlugin(name string) (*Plugin, error)` - Load plugin
- `EnablePlugin(name string) error` - Enable plugin
- `DisablePlugin(name string) error` - Disable plugin
- `ExecuteHook(hookName string, data interface{}) error` - Execute plugin hooks

**Plugin Lifecycle:**
1. Load: Read plugin metadata and code
2. Initialize: Call plugin's Init() function
3. Register: Register hooks and endpoints
4. Execute: Execute hooks during request processing
5. Shutdown: Call plugin's Shutdown() function

### 5.6 Auth Manager

**Responsibility:** Handle authentication, session management, and access control.

**Key Functions:**
- `Authenticate(credentials Credentials) (*User, error)` - Authenticate user
- `CreateSession(user *User) (*Session, error)` - Create session
- `ValidateSession(token string) (*Session, error)` - Validate session
- `CheckAccess(user *User, path string) bool` - Check access permissions

**Access Levels:**
- `public` - No authentication required
- `registered` - Requires authentication
- `paid` - Requires authentication + payment verification

---

## 6. Data Models

### 6.1 Page

```go
type Page struct {
    ID           string                 // Unique identifier (hash of path)
    Path         string                 // URL path
    FilePath     string                 // File system path
    Title        string                 // Page title
    Description  string                 // Page description
    Author       string                 // Content author
    Date         time.Time              // Publication date
    Modified     time.Time              // Last modified date
    Content      string                 // Rendered HTML content
    RawContent   []byte                 // Original content
    Frontmatter  map[string]interface{} // Parsed frontmatter
    AccessLevel  AccessLevel            // public, registered, paid
    RequiredRole string                 // Required role if not public
    Layout       string                 // Template layout
    Tags         []string               // Content tags
    Categories   []string               // Content categories
    Draft        bool                   // Draft status
    Featured     bool                   // Featured flag
    Weight       int                    // Sort weight
    Metadata     map[string]interface{} // Custom metadata
}
```

### 6.2 User

```go
type User struct {
    ID           string                 // Unique user ID
    Email        string                 // User email
    PasswordHash string                 // Hashed password (if applicable)
    Name         string                 // Display name
    Role         UserRole               // admin, editor, subscriber
    PaymentStatus PaymentStatus         // none, pending, active, expired
    Metadata     map[string]interface{} // Custom user data
    CreatedAt    time.Time              // Account creation time
    UpdatedAt    time.Time              // Last update time
}

type UserRole string
const (
    RoleAdmin      UserRole = "admin"
    RoleEditor     UserRole = "editor"
    RoleSubscriber UserRole = "subscriber"
)

type PaymentStatus string
const (
    PaymentNone    PaymentStatus = "none"
    PaymentPending PaymentStatus = "pending"
    PaymentActive  PaymentStatus = "active"
    PaymentExpired PaymentStatus = "expired"
)
```

### 6.3 Session

```go
type Session struct {
    ID        string                 // Session ID
    UserID    string                 // Associated user ID
    Token     string                 // Session token
    ExpiresAt time.Time              // Expiration time
    CreatedAt time.Time              // Creation time
    IPAddress string                 // Client IP
    UserAgent string                 // Client user agent
    Data      map[string]interface{} // Session data
}
```

### 6.4 Plugin

```go
type Plugin struct {
    ID          string                 // Unique plugin ID
    Name        string                 // Plugin name
    Version     string                 // Plugin version
    Author      string                 // Plugin author
    Description string                 // Plugin description
    Enabled     bool                   // Enabled status
    Hooks       map[string]HookFunc    // Registered hooks
    Config      map[string]interface{} // Plugin configuration
    Assets      map[string][]byte      // Plugin assets
    Templates   map[string]string      // Plugin templates
}

type HookFunc func(ctx *HookContext) error

type HookContext struct {
    HookName string                 // Name of the hook being executed
    Data     interface{}             // Hook data
    Page     *Page                   // Current page (if applicable)
    User     *User                   // Current user (if applicable)
    Request  *http.Request           // HTTP request
    Response http.ResponseWriter     // HTTP response
    Vars     map[string]interface{}  // Shared variables
}
```

### 6.5 Theme

```go
type Theme struct {
    Name        string                 // Theme name
    Version     string                 // Theme version
    Author      string                 // Theme author
    Description string                 // Theme description
    ParentTheme string                 // Parent theme (for child themes)
    Templates   map[string]*template.Template  // Theme templates
    Assets      map[string][]byte      // Theme assets (CSS, JS)
    Config      ThemeConfig            // Theme configuration
}

type ThemeConfig struct {
    Layouts      []string              // Available layouts
    CustomFields map[string]FieldDef   // Custom field definitions
    Settings     map[string]interface{} // Theme settings
}
```

---

## 7. Content Processing Pipeline

### 7.1 Request Flow

```
HTTP Request
    │
    ▼
┌─────────────────┐
│  Router         │ Match URL to handler
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Middleware     │ Auth, logging, CORS
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Handler        │ Determine content type
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content Loader │ Load file from disk/cache
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Plugin Hook    │ pre_render
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Template Engine│ Render Markdown/Templates
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Theme Engine   │ Apply layout (header/footer)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Plugin Hook    │ post_render
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cache          │ Store rendered output
└────────┬────────┘
         │
         ▼
HTTP Response
```

### 7.2 Pipeline Stages

**Stage 1: Request Routing**
- Match URL to content file
- Apply URL rewrites
- Handle redirects

**Stage 2: Authentication**
- Validate session token
- Load user data
- Check access permissions

**Stage 3: Content Loading**
- Check cache
- Read file from disk
- Parse frontmatter

**Stage 4: Pre-Render Hooks**
- Execute plugin hooks
- Modify content data
- Add dynamic data

**Stage 5: Rendering**
- Process Go templates
- Convert Markdown to HTML
- Apply template functions

**Stage 6: Layout Application**
- Load theme templates
- Wrap content with header/footer
- Inject navigation

**Stage 7: Post-Render Hooks**
- Execute plugin hooks
- Modify HTML output
- Add analytics tracking

**Stage 8: Response**
- Set HTTP headers
- Write response body
- Update cache

### 7.3 Error Handling

- 404: File not found → Serve custom 404 page
- 403: Access denied → Redirect to login or show error
- 500: Server error → Log error and show generic error page
- Plugin errors: Log and continue processing

---

## 8. Plugin System

### 8.1 Plugin Architecture

Plugins extend Servetree functionality without modifying core code. They can:
- Register hooks at various pipeline stages
- Add custom HTTP endpoints
- Provide template functions
- Store and retrieve data
- Integrate with external services

**Multi-Language Support (In-Process Only):**
Servetree v1.0 supports plugins written in multiple languages, all running in-process for simplicity and performance:
- **Go (native)** - Best performance, full API access, statically compiled into Servetree binary
- **Lua (embedded)** - Lightweight scripting, runs in-process via gopher-lua, loaded dynamically
- **JavaScript (embedded)** - Familiar to web developers, runs via goja, loaded dynamically

**Note:** External process plugins (Python, Ruby, etc.) are planned for future versions but not included in v1.0 to maintain simplicity and security.

**For detailed plugin development instructions, see the [Plugin Development Guide](plugin-development-guide.md).**

### 8.2 Plugin Structure Overview

**Lua/JavaScript Plugins (Dynamically Loaded):**
- Located in `/content/plugins/myplugin/`
- Can be added/removed without recompiling
- Sandboxed execution
- Recommended for most use cases

**Go Plugins (Statically Compiled):**
- Located in `servetree-source/plugins/myplugin/`
- Compiled into Servetree binary
- Requires recompilation to enable/disable
- Best performance and full API access

See [Plugin Development Guide](plugin-development-guide.md) for complete structure details.

### 8.3 Plugin Metadata

Every plugin requires a `plugin.yaml` file with basic metadata. The metadata defines:
- Plugin name, version, author, and license
- Programming language (go, lua, javascript)
- Entry point file
- Dependencies on other plugins
- Required permissions
- Configuration schema

See [Plugin Development Guide](plugin-development-guide.md) for complete metadata specification.

### 8.4 Plugin Development

For detailed instructions on writing plugins, including:
- Complete API documentation for Go, Lua, and JavaScript
- Available hooks and their contexts
- Template function registration
- HTTP endpoint creation
- Plugin storage API
- Testing and debugging

**Refer to the [Plugin Development Guide](plugin-development-guide.md).**

### 8.5 Plugin Manager - Multi-Language Implementation

**Go Implementation:**

```go
package plugin

import (
    "fmt"
    lua "github.com/yuin/gopher-lua"
    "github.com/dop251/goja"
)

type PluginManager struct {
    plugins      map[string]Plugin
    goPlugins    map[string]func() Plugin  // Go plugin constructors (registered at compile time)
    luaState     *lua.LState               // Shared Lua state
    jsRuntime    *goja.Runtime             // Shared JS runtime
}

type Plugin interface {
    Init(config map[string]interface{}) error
    RegisterHooks(registry *HookRegistry) error
    RegisterEndpoints(router *Router) error
    Shutdown() error
}

// RegisterGoPlugin is called at compile time to register Go plugins
func (pm *PluginManager) RegisterGoPlugin(name string, constructor func() Plugin) {
    pm.goPlugins[name] = constructor
}

// LoadPlugin loads and initializes a plugin based on language
// For Go plugins: instantiates from pre-registered constructor
// For Lua/JS plugins: loads from file system
func (pm *PluginManager) LoadPlugin(name string, path string) (Plugin, error) {
    // Check if it's a compiled-in Go plugin first
    if constructor, exists := pm.goPlugins[name]; exists {
        // Instantiate Go plugin from registered constructor
        return constructor(), nil
    }
    
    // Otherwise, read plugin metadata from file system
    metadata, err := pm.readMetadata(path)
    if err != nil {
        return nil, err
    }
    
    switch metadata.Language {
    case "go":
        // Go plugins must be pre-registered at compile time
        return nil, fmt.Errorf("Go plugin '%s' not found in compiled binary. Go plugins cannot be loaded dynamically - they must be compiled with Servetree for security reasons.", name)
    case "lua":
        return pm.loadLuaPlugin(path, metadata)
    case "javascript", "js":
        return pm.loadJavaScriptPlugin(path, metadata)
    default:
        return nil, fmt.Errorf("unsupported language: %s (v1.0 supports: go [compiled], lua, javascript)", metadata.Language)
    }
}

// LoadEnabledPlugins loads all plugins listed in config
func (pm *PluginManager) LoadEnabledPlugins(enabledPlugins []string, pluginsDir string) error {
    for _, pluginName := range enabledPlugins {
        pluginPath := filepath.Join(pluginsDir, pluginName)
        
        plugin, err := pm.LoadPlugin(pluginName, pluginPath)
        if err != nil {
            return fmt.Errorf("failed to load plugin %s: %w", pluginName, err)
        }
        
        pm.plugins[pluginName] = plugin
    }
    return nil
}

// Load Lua plugin
func (pm *PluginManager) loadLuaPlugin(path string, metadata PluginMetadata) (Plugin, error) {
    L := pm.luaState
    
    // Load plugin file
    if err := L.DoFile(filepath.Join(path, metadata.Entry)); err != nil {
        return nil, err
    }
    
    // Create Lua plugin wrapper
    plugin := &LuaPlugin{
        state:    L,
        path:     path,
        metadata: metadata,
    }
    
    // Register Servetree API in Lua
    pm.registerLuaAPI(L, plugin)
    
    return plugin, nil
}

// Register Servetree API functions in Lua
func (pm *PluginManager) registerLuaAPI(L *lua.LState, plugin *LuaPlugin) {
    // Create servetree table
    servetree := L.NewTable()
    
    // Logging API
    logTable := L.NewTable()
    L.SetField(logTable, "log", L.NewFunction(plugin.luaLog))
    L.SetField(servetree, "log", L.NewFunction(plugin.luaLog))
    
    // Cache API
    cacheTable := L.NewTable()
    L.SetField(cacheTable, "get", L.NewFunction(plugin.luaCacheGet))
    L.SetField(cacheTable, "set", L.NewFunction(plugin.luaCacheSet))
    L.SetField(cacheTable, "delete", L.NewFunction(plugin.luaCacheDelete))
    L.SetField(servetree, "cache", cacheTable)
    
    // HTTP API
    httpTable := L.NewTable()
    L.SetField(httpTable, "get", L.NewFunction(plugin.luaHTTPGet))
    L.SetField(httpTable, "post", L.NewFunction(plugin.luaHTTPPost))
    L.SetField(servetree, "http", httpTable)
    
    // JSON API
    jsonTable := L.NewTable()
    L.SetField(jsonTable, "encode", L.NewFunction(plugin.luaJSONEncode))
    L.SetField(jsonTable, "decode", L.NewFunction(plugin.luaJSONDecode))
    L.SetField(servetree, "json", jsonTable)
    
    // Set global
    L.SetGlobal("servetree", servetree)
}

// LuaPlugin wraps a Lua plugin
type LuaPlugin struct {
    state    *lua.LState
    path     string
    metadata PluginMetadata
    config   map[string]interface{}
}

func (lp *LuaPlugin) Init(config map[string]interface{}) error {
    lp.config = config
    
    // Call Lua init function
    if err := lp.state.CallByParam(lua.P{
        Fn:      lp.state.GetGlobal("init"),
        NRet:    1,
        Protect: true,
    }, lp.configToLuaTable(config)); err != nil {
        return err
    }
    
    ret := lp.state.Get(-1)
    lp.state.Pop(1)
    
    if ret.Type() == lua.LTBool && !lua.LVAsBool(ret) {
        return fmt.Errorf("plugin init returned false")
    }
    
    return nil
}

func (lp *LuaPlugin) RegisterHooks(registry *HookRegistry) error {
    // Call Lua register_hooks function
    if err := lp.state.CallByParam(lua.P{
        Fn:      lp.state.GetGlobal("register_hooks"),
        NRet:    1,
        Protect: true,
    }); err != nil {
        return err
    }
    
    hooks := lp.state.Get(-1)
    lp.state.Pop(1)
    
    if hooks.Type() == lua.LTTable {
        hooksTable := hooks.(*lua.LTable)
        hooksTable.ForEach(func(key, value lua.LValue) {
            hookName := key.String()
            hookFunc := value.(*lua.LFunction)
            
            // Register hook wrapper
            registry.Register(hookName, func(ctx *HookContext) error {
                return lp.callLuaHook(hookFunc, ctx)
            })
        })
    }
    
    return nil
}

func (lp *LuaPlugin) callLuaHook(fn *lua.LFunction, ctx *HookContext) error {
    // Convert HookContext to Lua table
    luaCtx := lp.hookContextToLua(ctx)
    
    // Call Lua function
    if err := lp.state.CallByParam(lua.P{
        Fn:      fn,
        NRet:    1,
        Protect: true,
    }, luaCtx); err != nil {
        return err
    }
    
    ret := lp.state.Get(-1)
    lp.state.Pop(1)
    
    if ret.Type() == lua.LTBool && !lua.LVAsBool(ret) {
        return fmt.Errorf("hook returned false")
    }
    
    // Extract modified context
    lp.luaToHookContext(luaCtx, ctx)
    
    return nil
}

// Lua API implementations
func (lp *LuaPlugin) luaLog(L *lua.LState) int {
    level := L.CheckString(1)
    message := L.CheckString(2)
    
    // Call Servetree logger
    logger.Log(level, message)
    
    return 0
}

func (lp *LuaPlugin) luaCacheGet(L *lua.LState) int {
    key := L.CheckString(1)
    
    value, exists := cacheManager.Get(key)
    if !exists {
        L.Push(lua.LNil)
        return 1
    }
    
    L.Push(lp.goToLuaValue(value))
    return 1
}

func (lp *LuaPlugin) luaCacheSet(L *lua.LState) int {
    key := L.CheckString(1)
    value := L.CheckAny(2)
    ttl := L.OptInt(3, 0)
    
    cacheManager.Set(key, lp.luaToGoValue(value), time.Duration(ttl)*time.Second)
    
    return 0
}

// Helper: Convert Go map to Lua table
func (lp *LuaPlugin) configToLuaTable(config map[string]interface{}) *lua.LTable {
    table := lp.state.NewTable()
    for k, v := range config {
        table.RawSetString(k, lp.goToLuaValue(v))
    }
    return table
}

// Helper: Convert HookContext to Lua table
func (lp *LuaPlugin) hookContextToLua(ctx *HookContext) *lua.LTable {
    table := lp.state.NewTable()
    
    if ctx.Page != nil {
        pageTable := lp.state.NewTable()
        pageTable.RawSetString("path", lua.LString(ctx.Page.Path))
        pageTable.RawSetString("title", lua.LString(ctx.Page.Title))
        pageTable.RawSetString("content", lua.LString(ctx.Page.Content))
        // ... more fields
        
        metadataTable := lp.configToLuaTable(ctx.Page.Metadata)
        pageTable.RawSetString("metadata", metadataTable)
        
        table.RawSetString("page", pageTable)
    }
    
    if ctx.Data != nil {
        table.RawSetString("data", lua.LString(fmt.Sprintf("%v", ctx.Data)))
    }
    
    return table
}

func (lp *LuaPlugin) Shutdown() error {
    // Call Lua shutdown function if exists
    shutdown := lp.state.GetGlobal("shutdown")
    if shutdown.Type() == lua.LTFunction {
        lp.state.CallByParam(lua.P{
            Fn:      shutdown.(*lua.LFunction),
            NRet:    0,
            Protect: true,
        })
    }
    return nil
}
```

### 8.6 Plugin Security and Sandboxing

**Security Model:**
Each plugin language has different security characteristics:

**Go Plugins (Statically Compiled):**
- Compiled into Servetree binary at build time
- No dynamic loading of .so files (security risk eliminated)
- Code review happens before compilation
- Full access to memory and resources (trusted plugins only)
- Distributed as source code, not binaries
- Users compile their own custom Servetree build with desired plugins
- **Recommended for:** Official plugins, performance-critical features, core functionality

**Lua Plugins (Dynamically Loaded):**
- Sandboxed execution environment
- Restricted API surface
- Cannot access arbitrary files or system resources
- Loaded from `/plugins/` directory at runtime
- Can be enabled/disabled without recompiling
- **Recommended for:** Community plugins, content transformations, custom formatters

**JavaScript Plugins (Dynamically Loaded):**
- Sandboxed execution (goja runtime)
- Restricted API similar to Lua
- No access to Node.js APIs or filesystem
- Loaded from `/plugins/` directory at runtime
- Can be enabled/disabled without recompiling
- **Recommended for:** Web developers, JSON processing, frontend-related features

**Critical Security Decision:**
Go plugins are NOT loaded as dynamic objects (.so files) because:
- Dynamic object loading can execute arbitrary native code
- .so files can't be easily sandboxed
- Version mismatches can cause crashes
- Malicious .so files are a major security risk
- Static compilation allows thorough code review before deployment

**Python Plugins:**
- Run in separate process
- Process isolation provides security boundary
- Can be resource-limited via OS controls
- Suitable for community plugins with review

**Permission System:**

```yaml
# In plugin.yaml
permissions:
  - read_content              # Read content files
  - write_cache              # Write to cache
  - network_access           # Make HTTP requests
  - filesystem_read          # Read arbitrary files
  - filesystem_write         # Write arbitrary files (dangerous)
  - system_exec              # Execute system commands (dangerous)
  - plugin_install           # Install other plugins (dangerous)
```

**Sandboxing Implementation (Lua Example):**

```go
func createLuaSandbox() *lua.LState {
    L := lua.NewState()
    
    // Disable dangerous functions
    L.SetGlobal("dofile", lua.LNil)
    L.SetGlobal("loadfile", lua.LNil)
    L.SetGlobal("require", lua.LNil)  // Disabled, use plugin dependencies
    
    // Restrict os module
    osTable := L.NewTable()
    osTable.RawSetString("time", L.GetGlobal("os").(*lua.LTable).RawGetString("time"))
    osTable.RawSetString("date", L.GetGlobal("os").(*lua.LTable).RawGetString("date"))
    L.SetGlobal("os", osTable)
    
    // Restrict io module (no file access)
    L.SetGlobal("io", lua.LNil)
    
    // Set resource limits
    L.SetContext(context.WithTimeout(context.Background(), 30*time.Second))
    
    return L
}
```

**Resource Limits:**

```go
type PluginLimits struct {
    MaxMemory        int64         // Maximum memory usage
    MaxExecutionTime time.Duration // Maximum execution time per call
    MaxCPUPercent    float64      // Maximum CPU usage
    MaxFileSize      int64         // Maximum file size for reads
    RateLimit        int           // Requests per second
}
```

### 8.7 Plugin Performance Comparison

**Benchmark Results** (approximate, hardware-dependent):

| Language   | Startup Time | Hook Execution | Memory Overhead | Throughput    |
|------------|--------------|----------------|-----------------|---------------|
| Go         | ~0ms         | ~0.01ms        | 0 MB            | 100,000 req/s |
| Lua        | ~1ms         | ~0.05ms        | 2-5 MB          | 50,000 req/s  |
| JavaScript | ~5ms         | ~0.1ms         | 10-20 MB        | 20,000 req/s  |

**Recommendation:**
- **Go**: Performance-critical plugins, official plugins
- **Lua**: General-purpose plugins, community plugins (recommended)
- **JavaScript**: Frontend-related plugins, web developers

### 8.8 Plugin Language Selection Guide

**Choose Go when:**
- Maximum performance is critical
- Need direct access to Servetree internals
- Plugin will be officially maintained
- Complex data structures and type safety needed
- You're willing to maintain custom Servetree builds
- Plugin requires system-level access (carefully reviewed)
- **Tradeoff:** Users must compile custom binary with plugin
- **Example:** Core caching plugin, search indexer, authentication provider

**Choose Lua when:**
- Good performance with sandboxing needed
- Simple logic and transformations
- Quick prototyping
- Community-contributed plugins
- Most common use case (recommended for majority of plugins)
- Users can install without recompiling Servetree
- **Best for:** Content filters, simple analytics, shortcodes, custom formatters
- **Example:** Markdown extensions, reading time calculator, table of contents generator

**Choose JavaScript when:**
- Frontend developers writing plugins
- DOM manipulation or client-side logic
- JSON processing heavy
- Familiar syntax important
- Users can install without recompiling Servetree
- **Best for:** Social media widgets, JSON transformers, client-side rendering helpers
- **Example:** JSON-LD generator, social share buttons, embed handlers

**Decision Tree:**

```
Do you need maximum performance?
├─ Yes → Use Go (requires compilation)
└─ No → Continue...

Do you need system-level access?
├─ Yes → Use Go (requires compilation)
└─ No → Continue...

Are your users JavaScript developers?
├─ Yes → Use JavaScript (dynamic loading)
└─ No → Use Lua (dynamic loading)
```

**Distribution Consideration:**

| Language   | Distribution   | User Installation      | Updates          |
|------------|----------------|------------------------|------------------|
| Go         | Source code    | Recompile Servetree    | Recompile needed |
| Lua        | Source code    | Copy to /plugins/      | Replace files    |
| JavaScript | Source code    | Copy to /plugins/      | Replace files    |

**Note:** For v1.0, if you need Python/Ruby functionality (ML, data science libraries), consider:
1. Writing a Go plugin that calls external scripts (reviewed before compilation)
2. Using Lua with LuaSocket for external API calls
3. Waiting for v2.0 which will include external process plugins

### 8.9 Plugin Development Workflow

**Workflow depends on plugin language:**

#### For Lua/JavaScript Plugins (Dynamic)

**1. Create Plugin Structure:**
```bash
mkdir -p /content/plugins/myplugin/{templates,assets}
cd /content/plugins/myplugin
```

**2. Create plugin.yaml:**
```yaml
name: myplugin
version: 1.0.0
language: lua
entry: main.lua
```

**3. Write Plugin Code:**
```bash
# For Lua
nano main.lua

# For JavaScript
nano main.js
```

**4. Enable Plugin:**
```yaml
# Edit /content/config/site.yaml
plugins:
  enabled:
    - myplugin
```

**5. Server automatically loads plugin** (file watcher detects change)

#### For Go Plugins (Static Compilation)

**1. Clone Servetree Source:**
```bash
git clone https://github.com/yourorg/servetree.git
cd servetree
```

**2. Create Plugin in Source Tree:**
```bash
mkdir -p plugins/myplugin
cd plugins/myplugin
```

**3. Create plugin.yaml:**
```yaml
name: myplugin
version: 1.0.0
language: go
entry: myplugin.go
```

**4. Write Plugin Code:**
```bash
nano myplugin.go
# Implement Plugin interface
```

**5. Register Plugin:**
```go
// In plugins/registry.go or main.go
package main

import "github.com/yourorg/servetree/plugins/myplugin"

func init() {
    servetree.RegisterGoPlugin("myplugin", myplugin.New)
}
```

**6. Compile Servetree:**
```bash
cd ../..  # Back to servetree root
go build -o servetree cmd/servetree/main.go
```

**7. Deploy Custom Binary:**
```bash
./servetree run /content
```

**8. Enable Plugin:**
```yaml
# Edit /content/config/site.yaml
plugins:
  enabled:
    - myplugin  # Now available in compiled binary
```

**Testing:**
```bash
# Lua/JS plugins - immediate testing
servetree plugin validate myplugin
servetree plugin test myplugin

# Go plugins - test during development
cd plugins/myplugin
go test ./...
```

### 8.10 Plugin Debugging

**Lua Plugin Debugging:**
```lua
-- Add debug logging
function pre_render(ctx)
    servetree.log("debug", "pre_render called with page: " .. ctx.page.path)
    servetree.log("debug", "metadata: " .. inspect(ctx.page.metadata))
    
    -- Your plugin code
    
    servetree.log("debug", "pre_render completed")
    return true
end
```

**JavaScript Plugin Debugging:**
```javascript
// Add debug logging
function preRender(ctx) {
    servetree.log("debug", "preRender called with page: " + ctx.page.path);
    servetree.log("debug", "metadata: " + JSON.stringify(ctx.page.metadata));
    
    // Your plugin code
    
    servetree.log("debug", "preRender completed");
    return true;
}
```

**Plugin Test Framework:**
```go
// Test helper in Servetree
func TestPlugin(pluginPath string, testCases []TestCase) error {
    pm := NewPluginManager()
    plugin, err := pm.LoadPlugin(pluginPath)
    if err != nil {
        return err
    }
    
    for _, tc := range testCases {
        ctx := &HookContext{
            Page: tc.InputPage,
            Data: tc.InputData,
        }
        
        err := plugin.ExecuteHook(tc.HookName, ctx)
        if err != nil {
            return fmt.Errorf("test %s failed: %v", tc.Name, err)
        }
        
        if !tc.Validator(ctx) {
            return fmt.Errorf("test %s: validation failed", tc.Name)
        }
    }
    
    return nil
}
```

### 8.11 Plugin Distribution and Marketplace

**Plugin Registry:**
Servetree maintains a plugin registry at `https://plugins.servetree.org`

**Distribution Models:**

**Lua/JavaScript Plugins (Source Distribution):**
```bash
# Package plugin
servetree plugin package myplugin

# Creates: myplugin-1.0.0.tar.gz containing source code

# Publish to registry
servetree plugin publish myplugin-1.0.0.tar.gz --api-key=YOUR_KEY
```

**Installing Lua/JS Plugins:**
```bash
# Search for plugins
servetree plugin search analytics

# Install plugin (downloads to /plugins/)
servetree plugin install analytics

# Or specify version
servetree plugin install analytics@1.2.3

# Enable in config
nano /content/config/site.yaml
# Add 'analytics' to plugins.enabled
```

**Go Plugins (Source Distribution Only):**
Go plugins are distributed as source code, not compiled binaries:

```bash
# Browse Go plugins on registry
servetree plugin search --language=go

# Download Go plugin source
servetree plugin download search --language=go

# Adds plugin source to: servetree-source/plugins/search/

# User must compile their own binary:
cd servetree-source
go build -o servetree cmd/servetree/main.go

# Deploy custom binary
./servetree run /content
```

**Why Source-Only for Go Plugins?**
1. **Security:** No risk of malicious binaries
2. **Compatibility:** User compiles for their exact Go version and platform
3. **Transparency:** Users can inspect code before compiling
4. **Customization:** Users can modify plugin before compilation

**Plugin Package Format:**
```
myplugin-1.0.0.tar.gz
├── plugin.yaml           # Plugin metadata
├── main.lua              # For Lua plugins
├── main.js               # For JS plugins
├── myplugin.go           # For Go plugins (source only)
├── README.md
├── LICENSE
├── templates/
├── assets/
└── tests/
```

### 8.12 Plugin Migration Between Languages

Plugins can be migrated between languages if performance or security requirements change:

**Lua to Go Migration:**
```lua
-- Original Lua plugin
function pre_render(ctx)
    ctx.page.metadata.processed = true
    return true
end
```

```go
// Migrated Go plugin
func (p *MyPlugin) PreRender(ctx *plugin.HookContext) error {
    ctx.Page.Metadata["processed"] = true
    return nil
}
```

**Compatibility Layer:**
Servetree can provide a compatibility layer for gradual migration:
```yaml
# plugin.yaml
language: go
fallback_language: lua  # Fall back to Lua if Go fails
```

**Content Hooks:**
- `pre_load` - Before file is loaded
- `post_load` - After file is loaded
- `pre_render` - Before content is rendered
- `post_render` - After content is rendered
- `pre_cache` - Before content is cached
- `post_cache` - After content is cached

**Request Hooks:**
- `request_start` - Request received
- `request_auth` - After authentication
- `request_end` - Before response sent

**User Hooks:**
- `user_login` - User logs in
- `user_logout` - User logs out
- `user_register` - New user registration

**System Hooks:**
- `server_start` - Server started
- `server_shutdown` - Server shutting down
- `file_changed` - File modified
- `config_changed` - Configuration changed

---

### 8.13 Plugin Data Storage

Plugins can store data in:
- Configuration files (persistent)
- In-memory cache (temporary)
- External databases (via plugin)
- File system (in plugin directory)

```go
// Store plugin data
func (p *MyPlugin) SaveData(key string, value interface{}) error {
    return plugin.Store.Set("myplugin:"+key, value)
}

// Retrieve plugin data
func (p *MyPlugin) LoadData(key string) (interface{}, error) {
    return plugin.Store.Get("myplugin:" + key)
}
```

### 8.14 Common Plugin Examples

**Search Plugin:**
- Index all content on startup
- Provide search API endpoint
- Add search widget to pages

**Analytics Plugin:**
- Inject tracking code in all pages
- Provide analytics dashboard
- Track page views and visitor stats

**Comments Plugin:**
- Add comment form to posts
- Store comments in plugin storage
- Display comments with moderation

**Social Sharing Plugin:**
- Add social share buttons
- Generate Open Graph meta tags
- Track share counts

---

## 9. Theme System

### 9.1 Theme Architecture

Themes control the visual presentation of content. They define:
- Page layouts (templates)
- Styling (CSS)
- Client-side behavior (JavaScript)
- Custom template functions

### 9.2 Theme Structure

```
themes/
└── mytheme/
    ├── theme.yaml               # Theme metadata
    ├── templates/               # Template files
    │   ├── header.html          # Page header
    │   ├── footer.html          # Page footer
    │   ├── page.html            # Default page layout
    │   ├── post.html            # Blog post layout
    │   ├── archive.html         # Archive/listing layout
    │   ├── 404.html             # Error page
    │   └── partials/            # Reusable template parts
    │       ├── nav.html
    │       └── sidebar.html
    ├── assets/                  # Theme assets
    │   ├── css/
    │   │   ├── theme.css
    │   │   └── responsive.css
    │   ├── js/
    │   │   └── theme.js
    │   └── images/
    │       └── bg.jpg
    ├── config.yaml              # Theme configuration
    └── screenshot.png           # Theme preview
```

### 9.3 Theme Metadata (theme.yaml)

```yaml
name: mytheme
version: 1.0.0
author: Theme Author
description: A beautiful theme
license: MIT
tags:
  - blog
  - minimal

# Parent theme (for child themes)
parent: ""

# Required Servetree version
requires_servetree: ">= 1.0.0"

# Template layouts
layouts:
  - page                         # Default page
  - post                         # Blog post
  - archive                      # Archive/listing
  - custom                       # Custom layout

# Configuration options
config:
  colors:
    primary: "#007bff"
    secondary: "#6c757d"
  fonts:
    heading: "Georgia, serif"
    body: "Arial, sans-serif"
  layout:
    sidebar_position: right      # left | right | none
    max_width: 1200px

# Custom fields for content
custom_fields:
  hero_image:
    type: image
    description: Hero banner image
  reading_time:
    type: number
    description: Estimated reading time in minutes
```

### 9.4 Template System

**Template Variables:**

```html
<!-- Page data -->
{{ .Title }}                     <!-- Page title -->
{{ .Description }}               <!-- Page description -->
{{ .Content }}                   <!-- Rendered content -->
{{ .Author }}                    <!-- Content author -->
{{ .Date }}                      <!-- Publication date -->
{{ .Modified }}                  <!-- Last modified date -->
{{ .URL }}                       <!-- Page URL -->
{{ .Tags }}                      <!-- Content tags -->
{{ .Categories }}                <!-- Content categories -->

<!-- Site data -->
{{ .Site.Title }}                <!-- Site title -->
{{ .Site.Description }}          <!-- Site description -->
{{ .Site.BaseURL }}              <!-- Site base URL -->
{{ .Site.Language }}             <!-- Site language -->

<!-- Theme data -->
{{ .Theme.Config.colors.primary }}  <!-- Theme config -->

<!-- Navigation -->
{{ template "nav" . }}           <!-- Render navigation -->

<!-- Plugin widgets -->
{{ plugin "search" }}            <!-- Render plugin widget -->
```

**Template Functions:**

```html
<!-- URL generation -->
{{ url "/path" }}                <!-- Generate full URL -->
{{ asset "/css/style.css" }}     <!-- Generate asset URL -->

<!-- Date formatting -->
{{ dateFormat .Date "Jan 2, 2006" }}

<!-- String manipulation -->
{{ truncate .Description 100 }}
{{ lower .Title }}
{{ upper .Title }}

<!-- Conditionals -->
{{ if .Featured }}
  <span class="badge">Featured</span>
{{ end }}

<!-- Loops -->
{{ range .Tags }}
  <a href="/tags/{{ . }}">{{ . }}</a>
{{ end }}
```

**Example Template (templates/page.html):**

```html
{{ template "header" . }}

<main class="page-content">
  <article>
    <header>
      <h1>{{ .Title }}</h1>
      {{ if .Author }}
        <p class="author">By {{ .Author }}</p>
      {{ end }}
      {{ if .Date }}
        <time datetime="{{ .Date }}">{{ dateFormat .Date "Jan 2, 2006" }}</time>
      {{ end }}
    </header>
    
    <div class="content">
      {{ .Content }}
    </div>
    
    {{ if .Tags }}
      <footer class="tags">
        {{ range .Tags }}
          <a href="/tags/{{ . }}" class="tag">{{ . }}</a>
        {{ end }}
      </footer>
    {{ end }}
  </article>
</main>

{{ template "footer" . }}
```

### 9.5 Child Themes

Child themes inherit from parent themes and can override specific templates or assets:

```yaml
# child-theme/theme.yaml
name: mytheme-child
parent: mytheme
version: 1.0.0
```

Only override what you need:
```
child-theme/
├── theme.yaml
├── templates/
│   └── header.html              # Override parent header
└── assets/
    └── css/
        └── custom.css           # Additional styles
```

### 9.6 Responsive Design

Themes should support responsive design:

```css
/* Default (mobile-first) */
.container {
  padding: 1rem;
}

/* Tablet */
@media (min-width: 768px) {
  .container {
    padding: 2rem;
    max-width: 750px;
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .container {
    padding: 3rem;
    max-width: 1200px;
  }
}
```

---

## 10. Authentication and Authorization

### 10.1 Authentication Flow

**OAuth2 Flow:**
```
1. User clicks "Login"
2. Redirect to authentication provider
3. User authenticates with provider
4. Provider redirects back with authorization code
5. Exchange code for access token
6. Validate token and create session
7. Store session cookie
8. Redirect to requested page
```

**Session-Based Flow:**
```
1. User submits credentials
2. Validate credentials
3. Create session
4. Store session cookie
5. Redirect to requested page
```

### 10.2 Access Control

**Public Content:**
- No authentication required
- Accessible to all visitors

**Registered Content:**
- Requires authentication
- Accessible to logged-in users

**Paid Content:**
- Requires authentication + payment verification
- Payment status checked via plugin or external service

### 10.3 Session Management

**Session Storage:**
- In-memory (default, not persistent across restarts)
- Redis (recommended for production)
- Database (via plugin)

**Session Lifecycle:**
- Create: On successful authentication
- Validate: On each request
- Refresh: Before expiration
- Destroy: On logout or expiration

### 10.4 Middleware Chain

```go
// Authentication middleware
func AuthMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Get session token from cookie
        cookie, err := r.Cookie("session_token")
        if err != nil {
            // No session, continue as anonymous
            next.ServeHTTP(w, r)
            return
        }
        
        // Validate session
        session, err := authManager.ValidateSession(cookie.Value)
        if err != nil {
            // Invalid session, clear cookie
            http.SetCookie(w, &http.Cookie{
                Name:   "session_token",
                MaxAge: -1,
            })
            next.ServeHTTP(w, r)
            return
        }
        
        // Load user
        user, err := authManager.GetUser(session.UserID)
        if err != nil {
            next.ServeHTTP(w, r)
            return
        }
        
        // Add user to request context
        ctx := context.WithValue(r.Context(), "user", user)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// Access control middleware
func AccessControlMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Get page metadata
        page := getPageFromRequest(r)
        
        // Check access level
        if page.AccessLevel == "public" {
            next.ServeHTTP(w, r)
            return
        }
        
        // Get user from context
        user := r.Context().Value("user").(*User)
        if user == nil {
            // Redirect to login
            http.Redirect(w, r, "/login?return="+r.URL.Path, http.StatusFound)
            return
        }
        
        // Check role requirements
        if page.RequiredRole != "" && user.Role != page.RequiredRole {
            http.Error(w, "Access denied", http.StatusForbidden)
            return
        }
        
        // Check payment status for paid content
        if page.AccessLevel == "paid" && user.PaymentStatus != PaymentActive {
            http.Redirect(w, r, "/subscribe", http.StatusFound)
            return
        }
        
        next.ServeHTTP(w, r)
    })
}
```

---

## 11. External System Integration

### 11.1 Content Delivery Network (CDN)

**Purpose:** Serve static assets with low latency globally.

**Configuration:**
```yaml
cdn:
  enabled: true
  base_url: https://cdn.example.com
  assets_only: true              # Only serve assets from CDN
  paths:
    - /assets/*
    - /themes/*/assets/*
```

**Asset URL Generation:**
```go
func AssetURL(path string) string {
    if config.CDN.Enabled {
        return config.CDN.BaseURL + path
    }
    return config.Site.BaseURL + path
}
```

**Template Usage:**
```html
<link rel="stylesheet" href="{{ asset "/assets/site.css" }}">
<!-- Renders as: https://cdn.example.com/assets/site.css -->
```

### 11.2 Media Hosting Service

**Purpose:** Host and stream video and large multimedia files.

**Configuration:**
```yaml
media:
  provider: vimeo               # vimeo | youtube | custom
  base_url: https://player.vimeo.com
  api_key: YOUR_API_KEY
```

**Embed Syntax in Content:**
```markdown
[video:vimeo:123456789]
<!-- Renders as embedded Vimeo player -->

[video:youtube:dQw4w9WgXcQ]
<!-- Renders as embedded YouTube player -->

[video:custom:https://media.example.com/video.mp4]
<!-- Renders as HTML5 video player -->
```

**Plugin Implementation:**
```go
func (p *MediaPlugin) PreRender(ctx *plugin.HookContext) error {
    content := ctx.Page.Content
    
    // Replace video shortcodes with embeds
    re := regexp.MustCompile(`\[video:(\w+):([^\]]+)\]`)
    content = re.ReplaceAllStringFunc(content, func(match string) string {
        parts := re.FindStringSubmatch(match)
        provider := parts[1]
        videoID := parts[2]
        
        return p.renderEmbed(provider, videoID)
    })
    
    ctx.Page.Content = content
    return nil
}
```

### 11.3 Authentication Provider

**Purpose:** Provide authentication and authorization for paywalled content.

**Supported Providers:**
- OAuth2 (Google, GitHub, etc.)
- SAML
- JWT
- Custom authentication

**OAuth2 Integration:**
```go
type OAuth2Provider struct {
    clientID     string
    clientSecret string
    authURL      string
    tokenURL     string
    redirectURL  string
}

func (p *OAuth2Provider) GetAuthURL(state string) string {
    params := url.Values{
        "client_id":     {p.clientID},
        "redirect_uri":  {p.redirectURL},
        "response_type": {"code"},
        "state":         {state},
        "scope":         {"openid profile email"},
    }
    return p.authURL + "?" + params.Encode()
}

func (p *OAuth2Provider) ExchangeCode(code string) (*Token, error) {
    // Exchange authorization code for access token
    // ...
}

func (p *OAuth2Provider) GetUserInfo(token string) (*User, error) {
    // Fetch user information from provider
    // ...
}
```

---

## 12. HTTP API and Endpoints

### 12.1 Content Endpoints

**GET /**
- List all pages/posts
- Render homepage

**GET /{path}**
- Serve page content
- Apply theme layout
- Check access control

**GET /assets/{path}**
- Serve static assets
- Set cache headers
- Support range requests

**GET /themes/{theme}/assets/{path}**
- Serve theme assets
- Set cache headers

### 12.2 Authentication Endpoints

**GET /login**
- Display login page
- Support multiple auth providers

**POST /login**
- Process login credentials
- Create session
- Set session cookie

**GET /logout**
- Destroy session
- Clear session cookie
- Redirect to homepage

**GET /auth/callback**
- OAuth2 callback endpoint
- Exchange code for token
- Create session

### 12.3 File-Based Management (No Admin Endpoints)

**Philosophy:** All author and developer actions are file-based. There are no admin API endpoints.

**Plugin Management:**
- Enable plugin: Add to `plugins.enabled` list in `/config/site.yaml`
- Disable plugin: Remove from `plugins.enabled` list
- Configure plugin: Edit `plugins.config` in `/config/site.yaml`
- Install plugin: Copy plugin directory to `/plugins/`
- Uninstall plugin: Delete plugin directory from `/plugins/`

**Theme Management:**
- Activate theme: Set `theme.name` in `/config/site.yaml`
- Install theme: Copy theme directory to `/themes/`
- Configure theme: Edit theme settings in `/config/site.yaml`

**Cache Management:**
- Clear cache: Restart server or touch config file (triggers reload)
- File changes automatically invalidate related cache entries
- No API endpoint for cache clearing (DOS prevention)

**Content Management:**
- Create content: Add file to `/content/`
- Update content: Edit file in `/content/`
- Delete content: Remove file from `/content/`
- Organize content: Move files within `/content/`

**All changes are detected via file system watching and applied automatically.**

### 12.4 Plugin Endpoints

Plugins can register custom endpoints:

**GET /api/{plugin}/{endpoint}**
- Plugin-specific API endpoint
- Authenticated if required

**POST /api/{plugin}/{endpoint}**
- Plugin-specific API endpoint
- Support JSON payloads

### 12.5 API Response Formats

**HTML Response:**
```http
Content-Type: text/html; charset=utf-8
Cache-Control: public, max-age=3600
ETag: "abc123"

<!DOCTYPE html>
<html>...</html>
```

**JSON Response:**
```http
Content-Type: application/json
Cache-Control: no-cache

{
  "status": "ok",
  "data": {...}
}
```

**Error Response:**
```http
HTTP/1.1 404 Not Found
Content-Type: text/html

<!DOCTYPE html>
<html>
  <body>
    <h1>404 Not Found</h1>
  </body>
</html>
```

---

## 13. Caching Strategy

### 13.1 Cache Layers

**L1: In-Memory Cache**
- Rendered HTML pages
- Parsed templates
- File metadata
- LRU eviction policy
- Configurable size limit

**L2: Disk Cache**
- Persistent cache across restarts
- Rendered pages
- Compiled templates
- Configurable TTL

**L3: HTTP Cache**
- Browser caching via headers
- ETags for validation
- Last-Modified headers

### 13.2 Cache Keys

**Page Cache Key:**
```
page:{path}:{theme}:{user-role}:{modified-time}
```

**Template Cache Key:**
```
template:{theme}:{template-name}:{modified-time}
```

**Asset Cache Key:**
```
asset:{path}:{modified-time}
```

### 13.3 Cache Invalidation

**File Changes:**
- Invalidate affected page cache
- Invalidate parent directory cache
- Trigger re-indexing

**Theme Changes:**
- Invalidate all page caches
- Reload templates

**Plugin Changes:**
- Invalidate all page caches if plugin hooks render

**Manual Invalidation:**
- Admin API endpoint
- Clear all or specific patterns

### 13.4 Cache Headers

```go
func SetCacheHeaders(w http.ResponseWriter, modTime time.Time) {
    w.Header().Set("Cache-Control", "public, max-age=3600")
    w.Header().Set("Last-Modified", modTime.UTC().Format(http.TimeFormat))
    
    // Generate ETag
    etag := fmt.Sprintf(`"%x"`, md5.Sum([]byte(modTime.String())))
    w.Header().Set("ETag", etag)
}
```

---

## 14. File Watching and Hot Reload

### 14.1 File Watcher

Monitor file system for changes and trigger updates:

**Watched Paths:**
- `/content/*` - Content files
- `/themes/*` - Theme files
- `/plugins/*` - Plugin files
- `/config/*` - Configuration files

**Events:**
- Create: New file added
- Modify: File modified
- Delete: File removed
- Rename: File renamed

**Debouncing:**
- Group rapid changes
- Wait 500ms before processing
- Prevent duplicate events

### 14.2 Hot Reload Implementation

```go
type FileWatcher struct {
    watcher  *fsnotify.Watcher
    debounce time.Duration
    handlers map[string]func(event fsnotify.Event)
}

func (fw *FileWatcher) Start(rootPath string) error {
    watcher, err := fsnotify.NewWatcher()
    if err != nil {
        return err
    }
    fw.watcher = watcher
    
    // Watch recursively
    err = filepath.Walk(rootPath, func(path string, info os.FileInfo, err error) error {
        if info.IsDir() {
            return fw.watcher.Add(path)
        }
        return nil
    })
    if err != nil {
        return err
    }
    
    // Process events
    go fw.processEvents()
    
    return nil
}

func (fw *FileWatcher) processEvents() {
    timer := time.NewTimer(fw.debounce)
    timer.Stop()
    
    var pendingEvents []fsnotify.Event
    
    for {
        select {
        case event := <-fw.watcher.Events:
            pendingEvents = append(pendingEvents, event)
            timer.Reset(fw.debounce)
            
        case <-timer.C:
            fw.handleEvents(pendingEvents)
            pendingEvents = nil
        }
    }
}

func (fw *FileWatcher) handleEvents(events []fsnotify.Event) {
    for _, event := range events {
        // Determine file type
        ext := filepath.Ext(event.Name)
        
        if ext == ".md" || ext == ".html" {
            // Invalidate content cache
            cacheManager.Invalidate("page:" + event.Name)
            // Reload content
            contentLoader.ReloadFile(event.Name)
        } else if strings.Contains(event.Name, "/themes/") {
            // Invalidate all page cache
            cacheManager.Clear()
            // Reload theme
            themeManager.ReloadTheme()
        } else if strings.Contains(event.Name, "/plugins/") {
            // Reload plugin
            pluginManager.ReloadPlugin(event.Name)
        } else if strings.Contains(event.Name, "/config/") {
            // Reload configuration
            configLoader.Reload()
        }
    }
}
```

---

## 15. Command Line Interface

### 15.1 Commands

**help**
```bash
servetree help
```
Display help information and available commands.

**run**
```bash
servetree run <directory> [--port=<port>] [--host=<host>]
```
Start the web server serving the specified directory.

Options:
- `--port`: HTTP port (default: 8080)
- `--host`: Hostname (default: localhost)
- `--tls`: Enable TLS
- `--cert`: TLS certificate file
- `--key`: TLS key file

**generate-static**
```bash
servetree generate-static <directory> --outdir=<outdir>
```
Generate static HTML files from the content tree.

Options:
- `--outdir`: Output directory (required)
- `--base-url`: Base URL for links

**dump**
```bash
servetree dump <directory> --outdir=<outdir>
```
Dump the entire internal state for testing/debugging.

Options:
- `--outdir`: Output directory (required)
- `--format`: Output format (json, yaml)

**validate**
```bash
servetree validate <directory>
```
Validate content tree structure and configuration.

**plugin**
```bash
servetree plugin <action> <name>
```
Plugin information and testing (management is file-based only).

Actions:
- `list`: List all plugins (shows which are enabled in config)
- `info <name>`: Show plugin information and metadata
- `validate <name>`: Validate plugin structure and code
- `test <name>`: Run plugin tests

**theme**
```bash
servetree theme <action> <n>
```
Theme information (management is file-based only).

Actions:
- `list`: List all themes (shows which is active in config)
- `info <n>`: Show theme information and metadata

**Note:** To enable/disable plugins or activate themes, edit `/config/site.yaml` directly. The server will detect changes and reload automatically.

---

## 16. Logging and Monitoring

### 16.1 Structured Logging

Use structured logging (JSON format) for better parsing:

```json
{
  "timestamp": "2026-02-16T10:30:00Z",
  "level": "info",
  "message": "Request processed",
  "request_id": "abc123",
  "method": "GET",
  "path": "/blog/post1",
  "status": 200,
  "duration_ms": 45,
  "user_id": "user123",
  "ip": "192.168.1.1"
}
```

### 16.2 Log Levels

- **DEBUG**: Detailed debugging information
- **INFO**: General informational messages
- **WARN**: Warning messages
- **ERROR**: Error messages
- **FATAL**: Fatal errors that cause shutdown

### 16.3 Metrics

Track key performance indicators:

**Request Metrics:**
- Request count by path
- Request duration (p50, p95, p99)
- Error rate
- Cache hit rate

**System Metrics:**
- Memory usage
- CPU usage
- Goroutine count
- File descriptor count

**Content Metrics:**
- Total pages
- Total size
- Cache size
- Plugin count

### 16.4 Health Check Endpoint

**GET /health**
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "uptime_seconds": 3600,
  "checks": {
    "file_system": "ok",
    "cache": "ok",
    "plugins": "ok"
  }
}
```

---

## 17. Deployment

### 17.1 Single Binary Deployment

**Build:**
```bash
go build -o servetree cmd/servetree/main.go
```

**Run:**
```bash
./servetree run /path/to/content
```

### 17.2 Docker Deployment

**Dockerfile:**
```dockerfile
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY . .
RUN go build -o servetree cmd/servetree/main.go

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/servetree .
EXPOSE 8080
CMD ["./servetree", "run", "/content"]
```

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  servetree:
    build: .
    ports:
      - "8080:8080"
    volumes:
      - ./content:/content:ro
    environment:
      - PORT=8080
    restart: unless-stopped
```

### 17.3 Systemd Service

**servetree.service:**
```ini
[Unit]
Description=Servetree Web Server
After=network.target

[Service]
Type=simple
User=servetree
WorkingDirectory=/opt/servetree
ExecStart=/opt/servetree/servetree run /var/www/content --port=8080
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### 17.4 Reverse Proxy (Nginx)

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Cache static assets
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|woff|woff2|ttf|eot)$ {
        proxy_pass http://localhost:8080;
        proxy_cache_valid 200 1d;
        expires 1d;
        add_header Cache-Control "public, immutable";
    }
}
```

### 17.5 Environment Variables

Configuration via environment variables:

```bash
export SERVETREE_PORT=8080
export SERVETREE_HOST=0.0.0.0
export SERVETREE_TLS_ENABLED=true
export SERVETREE_TLS_CERT=/path/to/cert.pem
export SERVETREE_TLS_KEY=/path/to/key.pem
export SERVETREE_LOG_LEVEL=info
export SERVETREE_CACHE_SIZE=1000
```

---

## 18. Testing Strategy

### 18.1 Unit Tests

Test individual components in isolation:

```go
func TestContentLoader_LoadFile(t *testing.T) {
    loader := NewContentLoader("/test/content")
    
    file, err := loader.LoadFile("test.md")
    assert.NoError(t, err)
    assert.NotNil(t, file)
    assert.Equal(t, "test.md", file.Path)
}

func TestTemplateEngine_RenderMarkdown(t *testing.T) {
    engine := NewTemplateEngine()
    
    input := []byte("# Hello World")
    output, err := engine.RenderMarkdown(input, nil)
    
    assert.NoError(t, err)
    assert.Contains(t, string(output), "<h1>Hello World</h1>")
}
```

### 18.2 Integration Tests

Test component interactions:

```go
func TestContentPipeline(t *testing.T) {
    // Setup test environment
    loader := NewContentLoader("/test/content")
    engine := NewTemplateEngine()
    theme := LoadTheme("default")
    
    // Load content
    file, _ := loader.LoadFile("test.md")
    
    // Render
    html, _ := engine.RenderMarkdown(file.Content, file.Frontmatter)
    
    // Apply layout
    output, _ := theme.ApplyLayout(html, file.Frontmatter)
    
    // Verify
    assert.Contains(t, string(output), "<html>")
    assert.Contains(t, string(output), file.Frontmatter["title"])
}
```

### 18.3 End-to-End Tests

Test complete request flow:

```go
func TestHTTPServer(t *testing.T) {
    // Start test server
    srv := StartTestServer("/test/content")
    defer srv.Close()
    
    // Make request
    resp, err := http.Get(srv.URL + "/test-page")
    assert.NoError(t, err)
    assert.Equal(t, 200, resp.StatusCode)
    
    // Verify response
    body, _ := io.ReadAll(resp.Body)
    assert.Contains(t, string(body), "Test Page")
}
```

### 18.4 Plugin Tests

Test plugin functionality:

```go
func TestPlugin_PreRenderHook(t *testing.T) {
    plugin := &MyPlugin{}
    plugin.Init(map[string]interface{}{})
    
    ctx := &HookContext{
        Page: &Page{
            Content: "Original content",
        },
    }
    
    err := plugin.PreRender(ctx)
    assert.NoError(t, err)
    assert.NotEqual(t, "Original content", ctx.Page.Content)
}
```

### 18.5 Performance Tests

Benchmark critical paths:

```go
func BenchmarkContentLoader_LoadFile(b *testing.B) {
    loader := NewContentLoader("/test/content")
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        loader.LoadFile("test.md")
    }
}

func BenchmarkTemplateEngine_Render(b *testing.B) {
    engine := NewTemplateEngine()
    content := []byte("# Hello World\n\nThis is a test.")
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        engine.RenderMarkdown(content, nil)
    }
}
```

---

## 19. Performance Considerations

### 19.1 Content Loading

- **Lazy Loading**: Load files only when requested
- **Concurrent Loading**: Use goroutines for parallel file loading
- **Buffered Reading**: Use buffered I/O for large files
- **Index Caching**: Cache content index in memory

### 19.2 Template Rendering

- **Template Compilation**: Compile templates once at startup
- **Template Caching**: Cache compiled templates
- **Partial Rendering**: Only re-render changed sections
- **Concurrent Rendering**: Render multiple pages in parallel

### 19.3 HTTP Server

- **Connection Pooling**: Reuse HTTP connections
- **Response Compression**: Gzip/Brotli compression
- **HTTP/2 Support**: Enable HTTP/2 for multiplexing
- **Keep-Alive**: Enable connection keep-alive

### 19.4 Caching

- **Multi-Level Cache**: L1 (memory), L2 (disk), L3 (HTTP)
- **Cache Warming**: Pre-populate cache at startup
- **Smart Invalidation**: Only invalidate affected entries
- **Cache Statistics**: Monitor hit/miss rates

### 19.5 Resource Limits

- **Memory Limits**: Set maximum cache size
- **File Descriptor Limits**: Monitor open file count
- **Goroutine Limits**: Limit concurrent operations
- **Rate Limiting**: Limit requests per IP

---

## 20. Security Considerations

### 20.1 Input Validation

- **Path Traversal**: Prevent `../` in file paths
- **File Type Validation**: Only allow expected file types
- **Size Limits**: Enforce maximum file sizes
- **Sanitization**: Sanitize user input in templates

### 20.2 Authentication

- **Secure Storage**: Hash passwords with bcrypt
- **Session Security**: Use secure, HTTP-only cookies
- **CSRF Protection**: Implement CSRF tokens
- **Rate Limiting**: Limit login attempts

### 20.3 Authorization

- **Least Privilege**: Grant minimum required permissions
- **Role-Based Access**: Implement RBAC
- **Path-Based Rules**: Control access by URL path
- **Content-Level Rules**: Control access per page

### 20.4 Content Security

- **XSS Prevention**: Escape HTML in templates
- **Content Security Policy**: Set CSP headers
- **Iframe Protection**: Set X-Frame-Options
- **MIME Type Sniffing**: Set X-Content-Type-Options

### 20.5 Transport Security

- **TLS/HTTPS**: Use TLS 1.2+
- **HSTS**: Enable Strict-Transport-Security
- **Secure Cookies**: Use secure flag on cookies
- **Certificate Validation**: Validate SSL certificates

### 20.6 Plugin Security

- **Sandboxing**: Isolate plugin execution
- **Code Review**: Review plugin code
- **Permission System**: Control plugin capabilities
- **Signature Verification**: Verify plugin signatures

---

## Appendix A: Configuration Examples

### Complete site.yaml Example

```yaml
server:
  port: 8080
  hostname: blog.example.com
  tls:
    enabled: true
    cert: /etc/ssl/certs/blog.crt
    key: /etc/ssl/private/blog.key
  read_timeout: 30s
  write_timeout: 30s

site:
  title: Tech Blog
  description: A blog about technology
  language: en
  base_url: https://blog.example.com

branding:
  favicon: /assets/favicon.ico
  logo: /assets/logo.png
  css_file: /assets/site.css

theme:
  name: minimal

plugins:
  enabled:
    - search
    - analytics
    - comments
  config:
    search:
      index_content: true
      min_search_length: 3
    analytics:
      tracking_id: UA-XXXXX-Y
    comments:
      moderation: true

cdn:
  enabled: true
  base_url: https://cdn.example.com
  assets_only: true

auth:
  enabled: true
  provider: oauth2
  config_file: /config/auth.yaml

content:
  default_author: Tech Team
  date_format: "January 2, 2006"
  timezone: America/New_York
```

---

## Appendix B: Glossary

**Content File**: A Markdown or HTML file in the `/content` directory

**Frontmatter**: YAML metadata at the beginning of a content file

**Theme**: A collection of templates and assets that define visual presentation

**Plugin**: A module that extends Servetree functionality

**Hook**: An extension point where plugins can inject behavior

**Layout**: A theme template that wraps content

**Access Level**: Permission level required to view content (public, registered, paid)

**Session**: An authenticated user's browsing session

**Cache**: Temporary storage for rendered content to improve performance

---

## Appendix C: File Format Specifications

### Markdown File Format

```markdown
---
title: My Post
author: John Doe
date: 2026-02-16
tags:
  - golang
  - cms
---

# My Post

Content goes here.
```

### Theme Configuration Format

```yaml
name: mytheme
version: 1.0.0
author: Theme Author
layouts:
  - page
  - post
config:
  colors:
    primary: "#007bff"
```

### Plugin Configuration Format

```yaml
name: myplugin
version: 1.0.0
type: go
hooks:
  - pre_render
  - post_render
```

---

**End of Specification**
