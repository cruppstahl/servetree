# Servetree Plugin Development Guide

**Version:** 1.0.0  
**Last Updated:** 2026-02-16

A comprehensive guide for writing Servetree plugins in Go, Lua, or JavaScript.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Plugin Structure](#2-plugin-structure)
3. [Plugin Metadata](#3-plugin-metadata)
4. [Go Plugin API](#4-go-plugin-api)
5. [Lua Plugin API](#5-lua-plugin-api)
6. [JavaScript Plugin API](#6-javascript-plugin-api)
7. [Available Hooks](#7-available-hooks)
8. [Template Functions](#8-template-functions)
9. [HTTP Endpoints](#9-http-endpoints)
10. [Plugin Storage](#10-plugin-storage)
11. [Testing Plugins](#11-testing-plugins)
12. [Examples](#12-examples)

---

## 1. Overview

### What is a Plugin?

A Servetree plugin extends the functionality of the CMS by:
- Intercepting and modifying content at various stages (hooks)
- Adding custom HTTP endpoints
- Providing custom template functions
- Storing and retrieving data
- Integrating with external services

### Supported Languages

**Go (Statically Compiled):**
- Best performance
- Full API access
- Must be compiled into Servetree binary
- Use for: Core features, performance-critical operations

**Lua (Dynamically Loaded):**
- Good performance
- Sandboxed execution
- Loaded at runtime
- Use for: Content transformations, most plugins

**JavaScript (Dynamically Loaded):**
- Familiar syntax
- Sandboxed execution
- Loaded at runtime
- Use for: JSON processing, web developers

---

## 2. Plugin Structure

### Lua/JavaScript Plugins (Dynamic)

Located in content tree: `/content/plugins/myplugin/`

```
myplugin/
├── plugin.yaml              # Required: Plugin metadata
├── main.lua                 # Required: Lua entry point
│   OR main.js               # Required: JS entry point
├── templates/               # Optional: HTML templates
│   └── widget.html
├── assets/                  # Optional: CSS/JS assets
│   ├── plugin.css
│   └── plugin.js
├── config.yaml              # Optional: Default configuration
├── README.md                # Optional: Documentation
└── tests/                   # Optional: Test files
    └── test.lua
```

### Go Plugins (Static)

Located in Servetree source tree: `servetree-source/plugins/myplugin/`

```
myplugin/
├── plugin.yaml              # Required: Plugin metadata
├── myplugin.go              # Required: Plugin implementation
├── myplugin_test.go         # Recommended: Unit tests
├── templates/               # Optional: HTML templates
│   └── widget.html
├── assets/                  # Optional: CSS/JS assets
│   ├── plugin.css
│   └── plugin.js
└── README.md                # Recommended: Documentation
```

---

## 3. Plugin Metadata

### plugin.yaml

Every plugin must have a `plugin.yaml` file with metadata:

```yaml
# Required fields
name: myplugin               # Unique plugin name (lowercase, no spaces)
version: 1.0.0               # Semantic version
language: lua                # go | lua | javascript
entry: main.lua              # Main file (main.lua, main.js, or myplugin.go)

# Recommended fields
author: Your Name
description: Brief description of what the plugin does
license: MIT
homepage: https://github.com/yourname/myplugin

# Optional: Dependencies on other plugins
dependencies:
  servetree:
    - otherplugin >= 1.0.0
  external:                  # External packages (Lua/JS only)
    lua:
      - luasocket >= 3.0
    javascript:
      - crypto-js >= 4.0.0

# Required Servetree version
requires_servetree: ">= 1.0.0"

# Hooks this plugin uses
hooks:
  - pre_render
  - post_render

# Custom endpoints
endpoints:
  - path: /api/myplugin
    method: GET
    handler: HandleAPI

# Template functions provided
template_functions:
  - name: my_function
    handler: MyFunction

# Configuration schema
config_schema:
  api_key:
    type: string
    required: false
    description: Optional API key for external service
  enabled:
    type: boolean
    default: true
  max_items:
    type: integer
    default: 10
    min: 1
    max: 100

# Permissions required
permissions:
  - read_content              # Read content files
  - write_cache              # Write to cache
  - network_access           # Make HTTP requests
```

### Configuration Schema Types

- `string` - Text value
- `boolean` - true/false
- `integer` - Whole number
- `number` - Floating point number
- `array` - List of values
- `object` - Nested configuration

---

## 4. Go Plugin API

### Plugin Interface

```go
// File: myplugin.go
package myplugin

import (
    "github.com/servetree/plugin"
)

type MyPlugin struct {
    config map[string]interface{}
}

// Required: Initialize plugin
func (p *MyPlugin) Init(config map[string]interface{}) error {
    p.config = config
    // Perform initialization
    return nil
}

// Required: Register hooks
func (p *MyPlugin) RegisterHooks(registry *plugin.HookRegistry) error {
    registry.Register("pre_render", p.PreRender)
    registry.Register("post_render", p.PostRender)
    return nil
}

// Required: Register HTTP endpoints
func (p *MyPlugin) RegisterEndpoints(router *plugin.Router) error {
    router.GET("/api/myplugin", p.HandleAPI)
    router.POST("/api/myplugin", p.HandlePost)
    return nil
}

// Optional: Register template functions
func (p *MyPlugin) RegisterTemplateFuncs(funcs *plugin.TemplateFuncMap) error {
    (*funcs)["my_upper"] = p.ToUpper
    return nil
}

// Required: Cleanup on shutdown
func (p *MyPlugin) Shutdown() error {
    // Cleanup resources
    return nil
}

// Required: Export constructor
func New() plugin.Plugin {
    return &MyPlugin{}
}
```

### Hook Context

```go
type HookContext struct {
    HookName string                 // Name of current hook
    Page     *Page                   // Current page (may be nil)
    User     *User                   // Current user (may be nil)
    Request  *http.Request           // HTTP request
    Response http.ResponseWriter     // HTTP response
    Data     interface{}             // Hook-specific data
    Vars     map[string]interface{}  // Shared variables between hooks
}

type Page struct {
    Path        string
    Title       string
    Content     string
    Author      string
    Date        time.Time
    Metadata    map[string]interface{}
    Tags        []string
    Categories  []string
}
```

### Hook Implementation Example

```go
func (p *MyPlugin) PreRender(ctx *plugin.HookContext) error {
    if ctx.Page == nil {
        return nil
    }
    
    // Add custom metadata
    ctx.Page.Metadata["processed_by"] = "myplugin"
    ctx.Page.Metadata["word_count"] = p.countWords(ctx.Page.Content)
    
    // Store data for post_render hook
    ctx.Vars["custom_data"] = "some value"
    
    return nil
}

func (p *MyPlugin) PostRender(ctx *plugin.HookContext) error {
    html := string(ctx.Data.([]byte))
    
    // Modify rendered HTML
    html = strings.Replace(html, "<!-- plugin-marker -->", 
        "<div>Inserted by plugin</div>", 1)
    
    ctx.Data = []byte(html)
    return nil
}
```

### HTTP Endpoint Example

```go
func (p *MyPlugin) HandleAPI(ctx *plugin.RequestContext) error {
    // Get query parameters
    query := ctx.Request.URL.Query()
    param := query.Get("param")
    
    // Return JSON response
    return ctx.JSON(map[string]interface{}{
        "status": "ok",
        "param":  param,
        "user":   ctx.User,
    })
}

func (p *MyPlugin) HandlePost(ctx *plugin.RequestContext) error {
    // Parse JSON body
    var data map[string]interface{}
    if err := ctx.ParseJSON(&data); err != nil {
        return ctx.Error(400, "Invalid JSON")
    }
    
    // Process and respond
    result := p.processData(data)
    return ctx.JSON(result)
}
```

### Template Function Example

```go
func (p *MyPlugin) ToUpper(input string) string {
    return strings.ToUpper(input)
}

// Used in templates as:
// {{ my_upper "hello" }}  → HELLO
```

---

## 5. Lua Plugin API

### Plugin Structure

```lua
-- File: main.lua

-- Plugin configuration (set by Servetree on init)
local config = {}

-- Init function called when plugin loads
function init(cfg)
    config = cfg
    servetree.log("info", "Plugin initialized")
    return true  -- Return false to abort loading
end

-- Register hooks
function register_hooks()
    return {
        pre_render = pre_render,
        post_render = post_render,
        user_login = on_user_login
    }
end

-- Register HTTP endpoints
function register_endpoints()
    return {
        {
            path = "/api/myplugin",
            method = "GET",
            handler = handle_api
        },
        {
            path = "/api/myplugin",
            method = "POST",
            handler = handle_post
        }
    }
end

-- Register template functions
function register_template_functions()
    return {
        my_upper = function(str)
            return string.upper(str)
        end,
        my_format = function(str, arg)
            return string.format(str, arg)
        end
    }
end

-- Shutdown function
function shutdown()
    servetree.log("info", "Plugin shutting down")
    return true
end
```

### Hook Implementation

```lua
function pre_render(ctx)
    -- ctx.page contains page data
    local page = ctx.page
    
    -- Add metadata
    page.metadata.processed_by = "myplugin"
    
    -- Count words
    local word_count = 0
    for word in page.content:gmatch("%S+") do
        word_count = word_count + 1
    end
    page.metadata.word_count = word_count
    
    -- Reading time (200 words per minute)
    page.metadata.reading_time = math.ceil(word_count / 200)
    
    -- Store data for other hooks
    ctx.vars.custom_data = "some value"
    
    return true  -- Return false to abort pipeline
end

function post_render(ctx)
    local html = ctx.data
    
    -- Modify HTML
    html = html:gsub("<!-- plugin-marker -->", 
        "<div>Inserted by plugin</div>")
    
    ctx.data = html
    return true
end

function on_user_login(ctx)
    local user = ctx.user
    servetree.log("info", "User logged in: " .. user.email)
    
    -- Store last login time
    servetree.cache.set("user:" .. user.id .. ":last_login", os.time())
    
    return true
end
```

### HTTP Endpoint Implementation

```lua
function handle_api(ctx)
    -- ctx.query contains query parameters
    -- ctx.user contains current user (may be nil)
    
    local response = {
        status = "ok",
        message = "Hello from Lua",
        user = ctx.user and ctx.user.email or "anonymous",
        query_param = ctx.query.param
    }
    
    return {
        status = 200,
        headers = {
            ["Content-Type"] = "application/json"
        },
        body = servetree.json.encode(response)
    }
end

function handle_post(ctx)
    -- Parse JSON body
    local body = servetree.json.decode(ctx.request.body)
    
    -- Process data
    local result = {
        received = body,
        processed = true
    }
    
    return {
        status = 200,
        body = servetree.json.encode(result)
    }
end
```

### Servetree Lua API

```lua
-- Logging
servetree.log(level, message)
-- level: "debug", "info", "warn", "error"

-- Cache operations
local value = servetree.cache.get(key)
servetree.cache.set(key, value, ttl)  -- ttl in seconds, optional
servetree.cache.delete(key)
servetree.cache.clear()

-- Content operations
local page = servetree.content.get(path)
local pages = servetree.content.list(pattern)
local results = servetree.content.search(query)

-- HTTP requests
local response = servetree.http.get(url, headers)
local response = servetree.http.post(url, body, headers)
local response = servetree.http.request(method, url, body, headers)

-- JSON operations
local json_string = servetree.json.encode(table)
local table = servetree.json.decode(json_string)

-- Template rendering
local html = servetree.template.render(template_string, data)

-- File operations (read-only)
local content = servetree.file.read(path)
local exists = servetree.file.exists(path)
local files = servetree.file.list(directory)

-- Plugin storage (persistent)
servetree.storage.set(key, value)
local value = servetree.storage.get(key)
servetree.storage.delete(key)
local keys = servetree.storage.list(prefix)

-- Time operations
local timestamp = servetree.time.now()
local formatted = servetree.time.format(timestamp, format)
local parsed = servetree.time.parse(string, format)
```

---

## 6. JavaScript Plugin API

### Plugin Structure

```javascript
// File: main.js

var config = {};

// Init function
function init(cfg) {
    config = cfg;
    servetree.log("info", "Plugin initialized");
    return true;
}

// Register hooks
function registerHooks() {
    return {
        pre_render: preRender,
        post_render: postRender,
        user_login: onUserLogin
    };
}

// Register endpoints
function registerEndpoints() {
    return [
        {
            path: "/api/myplugin",
            method: "GET",
            handler: handleAPI
        },
        {
            path: "/api/myplugin",
            method: "POST",
            handler: handlePost
        }
    ];
}

// Register template functions
function registerTemplateFunctions() {
    return {
        jsUpper: function(str) {
            return str.toUpperCase();
        },
        jsFormat: function(template, value) {
            return template.replace("{}", value);
        }
    };
}

// Shutdown
function shutdown() {
    servetree.log("info", "Plugin shutting down");
    return true;
}
```

### Hook Implementation

```javascript
function preRender(ctx) {
    var page = ctx.page;
    
    // Add metadata
    page.metadata.processed_by = "myplugin";
    page.metadata.timestamp = Date.now();
    
    // Count words
    var words = page.content.split(/\s+/).length;
    page.metadata.word_count = words;
    page.metadata.reading_time = Math.ceil(words / 200);
    
    // Store for other hooks
    ctx.vars.custom_data = "some value";
    
    return true;
}

function postRender(ctx) {
    var html = ctx.data;
    
    // Modify HTML
    html = html.replace("<!-- plugin-marker -->", 
        "<div>Inserted by plugin</div>");
    
    ctx.data = html;
    return true;
}

function onUserLogin(ctx) {
    var user = ctx.user;
    servetree.log("info", "User logged in: " + user.email);
    
    // Track login
    servetree.cache.set("login:" + user.id, Date.now(), 3600);
    
    return true;
}
```

### HTTP Endpoint Implementation

```javascript
function handleAPI(ctx) {
    return {
        status: 200,
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify({
            status: "ok",
            message: "Hello from JavaScript",
            user: ctx.user ? ctx.user.email : "anonymous",
            query: ctx.query.param
        })
    };
}

function handlePost(ctx) {
    var body = JSON.parse(ctx.request.body);
    
    var result = {
        received: body,
        processed: true
    };
    
    return {
        status: 200,
        body: JSON.stringify(result)
    };
}
```

### Servetree JavaScript API

Similar to Lua API:

```javascript
// Logging
servetree.log(level, message);

// Cache
servetree.cache.get(key);
servetree.cache.set(key, value, ttl);
servetree.cache.delete(key);

// HTTP
servetree.http.get(url, headers);
servetree.http.post(url, body, headers);

// JSON
JSON.stringify(object);
JSON.parse(string);

// Storage
servetree.storage.get(key);
servetree.storage.set(key, value);
servetree.storage.delete(key);
```

---

## 7. Available Hooks

Hooks are called at specific points during request processing. Return `false` (Lua/JS) or `error` (Go) to abort the pipeline.

### Content Hooks

**pre_load**
- Called before file is loaded from disk
- Context: File path
- Use: Check if file should be loaded, modify path

**post_load**
- Called after file is loaded, before parsing
- Context: Raw file content
- Use: Modify raw content, decrypt, decompress

**pre_parse**
- Called before frontmatter parsing
- Context: Raw content
- Use: Transform frontmatter format

**post_parse**
- Called after frontmatter parsing
- Context: Parsed frontmatter and content
- Use: Validate metadata, add defaults

**pre_render**
- Called before content is rendered to HTML
- Context: Page object with metadata and content
- Use: Transform content, add metadata, modify page data

**post_render**
- Called after content is rendered to HTML
- Context: Rendered HTML
- Use: Modify HTML, inject scripts, add elements

**pre_cache**
- Called before content is cached
- Context: Rendered page
- Use: Modify cache key, conditionally cache

**post_cache**
- Called after content is cached
- Context: Cache entry
- Use: Update indexes, warm related caches

### Request Hooks

**request_start**
- Called when HTTP request is received
- Context: HTTP request
- Use: Logging, rate limiting, custom routing

**request_route**
- Called after route matching
- Context: Matched route and parameters
- Use: Modify routing decision, add middleware

**request_auth**
- Called after authentication check
- Context: User (if authenticated)
- Use: Additional authorization, load user data

**request_error**
- Called when error occurs
- Context: Error object
- Use: Custom error handling, logging, alerts

**request_end**
- Called before response is sent
- Context: Response data
- Use: Add headers, modify response, metrics

### User Hooks

**user_login**
- Called when user successfully logs in
- Context: User object
- Use: Track logins, update user data, send notifications

**user_logout**
- Called when user logs out
- Context: User object
- Use: Clear caches, log event, cleanup

**user_register**
- Called when new user registers
- Context: User object
- Use: Send welcome email, initialize data, track signups

**user_update**
- Called when user profile is updated
- Context: User object with changes
- Use: Validate changes, sync to external systems

**user_delete**
- Called when user account is deleted
- Context: User object
- Use: Cleanup data, send confirmation, log deletion

### System Hooks

**server_start**
- Called when server is starting up
- Context: Configuration
- Use: Initialize resources, validate setup

**server_ready**
- Called when server is ready to accept requests
- Context: None
- Use: Warm caches, connect to services

**server_shutdown**
- Called when server is shutting down
- Context: None
- Use: Cleanup resources, close connections, flush data

**file_created**
- Called when new file is detected
- Context: File path
- Use: Process new content, update indexes

**file_modified**
- Called when file is modified
- Context: File path
- Use: Invalidate caches, reprocess content

**file_deleted**
- Called when file is deleted
- Context: File path
- Use: Remove from indexes, cleanup references

**config_changed**
- Called when configuration changes
- Context: Configuration object
- Use: Reload settings, restart services

**theme_changed**
- Called when active theme changes
- Context: Theme name
- Use: Clear caches, reload templates

**plugin_enabled**
- Called when plugin is enabled
- Context: Plugin name
- Use: Initialize plugin, log event

**plugin_disabled**
- Called when plugin is disabled
- Context: Plugin name
- Use: Cleanup plugin data, log event

---

## 8. Template Functions

Plugins can provide custom functions for use in templates.

### Template Context

Templates have access to:

```
{{ .Title }}              - Page title
{{ .Content }}            - Rendered content
{{ .Author }}             - Content author
{{ .Date }}               - Publication date
{{ .URL }}                - Page URL
{{ .Metadata }}           - Custom metadata map
{{ .Tags }}               - Content tags
{{ .Categories }}         - Content categories
{{ .Site.Title }}         - Site title
{{ .Site.BaseURL }}       - Site base URL
```

### Registering Template Functions

**Go:**
```go
func (p *MyPlugin) RegisterTemplateFuncs(funcs *plugin.TemplateFuncMap) error {
    (*funcs)["uppercase"] = func(s string) string {
        return strings.ToUpper(s)
    }
    (*funcs)["wordcount"] = func(s string) int {
        return len(strings.Fields(s))
    }
    return nil
}
```

**Lua:**
```lua
function register_template_functions()
    return {
        uppercase = function(str)
            return string.upper(str)
        end,
        wordcount = function(str)
            local count = 0
            for _ in str:gmatch("%S+") do
                count = count + 1
            end
            return count
        end
    }
end
```

**JavaScript:**
```javascript
function registerTemplateFunctions() {
    return {
        uppercase: function(str) {
            return str.toUpperCase();
        },
        wordcount: function(str) {
            return str.split(/\s+/).length;
        }
    };
}
```

### Using in Templates

```html
<h1>{{ uppercase .Title }}</h1>
<p>Word count: {{ wordcount .Content }}</p>
```

---

## 9. HTTP Endpoints

Plugins can register custom HTTP endpoints.

### Endpoint Registration

Endpoints are registered by returning an array from `register_endpoints()` or `RegisterEndpoints()`.

### Request Context

**Available in ctx:**
- `request` - HTTP request object
- `response` - HTTP response writer
- `user` - Current user (if authenticated)
- `query` - Query parameters
- `params` - URL path parameters
- `vars` - Shared variables

### Response Helpers

**Go:**
```go
ctx.JSON(data)                           // JSON response
ctx.HTML(html)                           // HTML response
ctx.Text(text)                           // Plain text
ctx.Error(code, message)                 // Error response
ctx.Redirect(url)                        // HTTP redirect
ctx.ParseJSON(&data)                     // Parse request body
```

**Lua/JS:**
```lua
return {
    status = 200,
    headers = {
        ["Content-Type"] = "application/json"
    },
    body = servetree.json.encode(data)
}
```

### Authentication

Check if user is authenticated:

```go
if ctx.User == nil {
    return ctx.Error(401, "Authentication required")
}
```

```lua
if not ctx.user then
    return {
        status = 401,
        body = "Authentication required"
    }
end
```

---

## 10. Plugin Storage

Plugins can store persistent data.

### Go API

```go
// Store data
plugin.Store.Set("myplugin:key", value)

// Retrieve data
value, err := plugin.Store.Get("myplugin:key")

// Delete data
plugin.Store.Delete("myplugin:key")

// List keys with prefix
keys, err := plugin.Store.List("myplugin:")
```

### Lua API

```lua
-- Store data
servetree.storage.set("myplugin:key", value)

-- Retrieve data
local value = servetree.storage.get("myplugin:key")

-- Delete data
servetree.storage.delete("myplugin:key")

-- List keys
local keys = servetree.storage.list("myplugin:")
```

### Best Practices

- **Namespace keys:** Prefix all keys with plugin name
- **Use colons:** Separate namespace parts with colons (`plugin:feature:id`)
- **Clean up:** Delete data in `shutdown()` if needed
- **Document:** Document storage format in README

---

## 11. Testing Plugins

### Lua/JavaScript Testing

Create test file in `tests/` directory:

```lua
-- File: tests/test.lua

function test_word_count()
    local text = "hello world test"
    local count = word_count(text)
    assert(count == 3, "Expected 3 words, got " .. count)
end

function test_uppercase()
    local result = my_upper("hello")
    assert(result == "HELLO", "Expected HELLO, got " .. result)
end
```

Run tests:
```bash
servetree plugin test myplugin
```

### Go Testing

```go
// File: myplugin_test.go
package myplugin

import "testing"

func TestPreRender(t *testing.T) {
    plugin := &MyPlugin{}
    plugin.Init(map[string]interface{}{})
    
    ctx := &HookContext{
        Page: &Page{
            Content: "test content",
        },
    }
    
    err := plugin.PreRender(ctx)
    if err != nil {
        t.Fatalf("PreRender failed: %v", err)
    }
    
    if ctx.Page.Metadata["processed_by"] != "myplugin" {
        t.Error("Expected metadata to be set")
    }
}
```

Run tests:
```bash
go test ./plugins/myplugin/
```

---

## 12. Examples

### Example 1: Reading Time Calculator (Lua)

```lua
-- File: main.lua
function init(config)
    return true
end

function register_hooks()
    return {
        pre_render = calculate_reading_time
    }
end

function calculate_reading_time(ctx)
    local page = ctx.page
    local content = page.content
    
    -- Count words
    local word_count = 0
    for word in content:gmatch("%S+") do
        word_count = word_count + 1
    end
    
    -- Calculate reading time (200 words per minute)
    local minutes = math.ceil(word_count / 200)
    
    -- Add to metadata
    page.metadata.word_count = word_count
    page.metadata.reading_time = minutes
    page.metadata.reading_time_text = minutes .. " min read"
    
    return true
end

function shutdown()
    return true
end
```

### Example 2: Analytics Tracker (JavaScript)

```javascript
// File: main.js
var config = {};

function init(cfg) {
    config = cfg;
    return true;
}

function registerHooks() {
    return {
        post_render: injectAnalytics
    };
}

function injectAnalytics(ctx) {
    if (!config.tracking_id) {
        return true;
    }
    
    var html = ctx.data;
    var script = '<script async src="https://www.googletagmanager.com/gtag/js?id=' + 
                 config.tracking_id + '"></script>' +
                 '<script>' +
                 'window.dataLayer = window.dataLayer || [];' +
                 'function gtag(){dataLayer.push(arguments);}' +
                 'gtag("js", new Date());' +
                 'gtag("config", "' + config.tracking_id + '");' +
                 '</script>';
    
    html = html.replace('</head>', script + '</head>');
    ctx.data = html;
    
    return true;
}

function shutdown() {
    return true;
}
```

### Example 3: Search Index (Go)

```go
package search

import (
    "strings"
    "github.com/servetree/plugin"
)

type SearchPlugin struct {
    index map[string][]string
}

func (p *SearchPlugin) Init(config map[string]interface{}) error {
    p.index = make(map[string][]string)
    return nil
}

func (p *SearchPlugin) RegisterHooks(registry *plugin.HookRegistry) error {
    registry.Register("post_render", p.IndexPage)
    return nil
}

func (p *SearchPlugin) RegisterEndpoints(router *plugin.Router) error {
    router.GET("/api/search", p.HandleSearch)
    return nil
}

func (p *SearchPlugin) IndexPage(ctx *plugin.HookContext) error {
    if ctx.Page == nil {
        return nil
    }
    
    // Extract words from content
    words := strings.Fields(strings.ToLower(ctx.Page.Content))
    
    // Build inverted index
    for _, word := range words {
        if len(word) > 3 {  // Skip short words
            p.index[word] = append(p.index[word], ctx.Page.Path)
        }
    }
    
    return nil
}

func (p *SearchPlugin) HandleSearch(ctx *plugin.RequestContext) error {
    query := strings.ToLower(ctx.Request.URL.Query().Get("q"))
    
    results := p.index[query]
    
    return ctx.JSON(map[string]interface{}{
        "query":   query,
        "results": results,
        "count":   len(results),
    })
}

func (p *SearchPlugin) Shutdown() error {
    return nil
}

func New() plugin.Plugin {
    return &SearchPlugin{}
}
```

---

## Quick Reference

### Hook Return Values

- **Go:** Return `error` (nil = success, error = abort)
- **Lua/JS:** Return `true` (success) or `false` (abort)

### Context Variables

All hooks receive a `ctx` parameter with:
- `page` - Current page object
- `user` - Current user (if authenticated)
- `request` - HTTP request
- `data` - Hook-specific data
- `vars` - Shared variables map

### Plugin Lifecycle

1. **Load** - Plugin code loaded
2. **Init** - `init()` called with configuration
3. **Register** - Hooks, endpoints, functions registered
4. **Execute** - Hooks called during request processing
5. **Shutdown** - `shutdown()` called on disable/restart

### Common Patterns

**Add metadata to all pages:**
```lua
function pre_render(ctx)
    ctx.page.metadata.my_field = "value"
    return true
end
```

**Modify HTML output:**
```lua
function post_render(ctx)
    local html = ctx.data
    html = html:gsub("pattern", "replacement")
    ctx.data = html
    return true
end
```

**Create API endpoint:**
```lua
function handle_api(ctx)
    return {
        status = 200,
        body = servetree.json.encode({status = "ok"})
    }
end
```

**Store persistent data:**
```lua
servetree.storage.set("myplugin:counter", 42)
local count = servetree.storage.get("myplugin:counter")
```

---

## Next Steps

1. **Choose a language:** Go for performance, Lua/JS for flexibility
2. **Create plugin structure:** Use examples above
3. **Implement hooks:** Start with `pre_render` or `post_render`
4. **Test thoroughly:** Use provided testing tools
5. **Document:** Write clear README with configuration options
6. **Share:** Publish to plugin registry

For more information, see the complete Servetree documentation.
