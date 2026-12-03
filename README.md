# n8n-nodes-mixpost

This is an n8n community node that lets you integrate [Mixpost](https://mixpost.app) with your n8n workflows.

Mixpost is a self-hosted social media management software that helps you schedule and manage your social media content across multiple platforms including Facebook, Twitter/X, Instagram, LinkedIn, Pinterest, TikTok, YouTube, and more.

[n8n](https://n8n.io/) is a workflow automation platform.

## 🚀 Installation

### Automatic - From n8n UI (Recommended)

1. Navigate to **Settings** → **Community Nodes** in your n8n instance
2. Click **Install**
3. Enter `n8n-nodes-mixpost` in the package name field
4. Click **Install** to add it to your n8n instance

### Manual - Command Line Installation

Use this method if your n8n instance doesn't support installation through the in-app GUI.

#### Docker Installation

Access your Docker container:
```bash
docker exec -it <n8n_container_name> sh
```

Create `~/.n8n/nodes` if it doesn't already exist, and navigate into it:

```bash
mkdir ~/.n8n/nodes
cd ~/.n8n/nodes
npm init -y
```

Install the Mixpost node package:

```bash
npm install n8n-nodes-mixpost
```

Restart your n8n instance to load the new node.

#### Non-Docker Installation

Navigate to ` ~/.n8n`, and check if a `custom` folder exists. If not, create it, then add a new package.json file inside.

```bash
mkdir -p ~/.n8n/custom
npm init -y
```

Then, install the Mixpost node package:

```bash
npm install n8n-nodes-mixpost
```

Restart n8n to load the new node.

## 📋 Operations

### 📝 Posts
| Operation | Description |
|-----------|-------------|
| **Create** | Create a new social media post with content, media, and scheduling options. Can send it for approval |
| **Get** | Retrieve a specific post by UUID |
| **Get Many** | Retrieve multiple posts with filtering by status, approval state, account, or tags |
| **Update** | Replace a post's accounts, tags, versions and schedule. Anything left out is removed, so send the whole post |
| **Delete** | Delete a single post |
| **Delete Bulk** | Delete multiple posts at once |
| **Schedule** | Schedule a post at its current time or at a new one, optionally with its own time for some accounts, or publish it now. Can send it for approval instead |
| **Add to Queue** | Add a post to the publishing queue. Can send it for approval instead |
| **Send for Approval** | Send a post to an approver as it is, optionally to a chosen approver |
| **Withdraw From Approval** | Take a post you sent for approval back to draft |
| **Approve** | Approve a post for publishing |
| **Request Changes** | Return a post waiting for approval to its author as a draft, with a note on what to change |
| **Decline** | Decline a post waiting for approval, with an optional note for its author |
| **Move to Draft** | End a post's approval round without a verdict, optionally telling its author |
| **Retry Account** | Publish a post again to an account where it failed |

**Create**, **Schedule** and **Add to Queue** take two optional approval fields: **Send for Approval** sends the post to an approver even when you could publish it yourself, and **Approver ID** picks who gets it. Without an approver, the post goes to the author's manager, or to every approver when the author has none. A post created as a draft with **Send for Approval** goes for approval as it is, and the approver picks a time; it needs at least one account. Every post returned carries an `approval` object with its approval state.

A video in a content item can get a cover, given in two ways that can be combined:

- **Video Thumbnails** — an image from the media library, as `video_id=image_id` pairs, e.g. `4=9`. YouTube, Pinterest, LinkedIn, Mastodon, and Instagram and Facebook Page reels publish it.
- **Video Thumbnail Times** — a moment of the video in milliseconds, as `video_id=milliseconds` pairs, e.g. `4=2500`. TikTok takes only this.

Give both to cover every network. The video must be in the same content item's **Media IDs**. Since **Update** replaces the whole post, send the covers again to keep them.

A version's **Options** set what each network does with the post, one **Provider**, **Key** and **Value** per row, e.g. `instagram`, `type`, `reel`. A value is text, a number, `true` or `false`, or JSON for a list or an object:

| Provider | Key | Value |
|----------|-----|-------|
| `instagram` | `collaborators` | `["ana.maria", "bob"]` — up to 3 usernames, invited on a post, carousel or reel, never on a story |
| `tiktok` | `privacy_level` | `{"account-12": "PUBLIC_TO_EVERYONE"}` — per TikTok account id |

### ✅ Approvers
| Operation | Description |
|-----------|-------------|
| **Get Many** | List the members who can approve posts in your workspace, other than you. Your manager carries `is_manager: true`. Their `id` is the **Approver ID** to send a post to |

### 🏢 Workspaces
| Operation | Description |
|-----------|-------------|
| **Get Many** | List the workspaces your access token can reach, with your role in each |

### 👥 Accounts
| Operation | Description |
|-----------|-------------|
| **Get** | Retrieve details of a specific social media account |
| **Get Actions** | List what only the account's platform does, with the input each action takes |
| **Get Many** | List the connected social media accounts in your workspace, filtered by keyword, platform, group or lost connection |
| **Run Action** | Run one of the account's actions, with its input as JSON |

Pinterest accounts have two actions: `list-boards` reads the boards from Pinterest, and `create-board` creates one, e.g. Input `{"name": "Recipes", "privacy": "SECRET"}`. The board ids they return work right away in a post's `pinterest` / `boards` option.

### 📈 Analytics
| Operation | Description |
|-----------|-------------|
| **Get Summary** | Workspace analytics for a period: followers, growth, posts, audience chart and leaderboard ([reference](https://docs.mixpost.app/api/reference/get-analytics-summary)) |
| **Get Account Analytics** | One type of analytics of an account — overview, content, insights and more, depending on the provider ([reference](https://docs.mixpost.app/api/reference/get-account-analytics)) |
| **Get Post Analytics** | How a published post performed on each account it went out to ([reference](https://docs.mixpost.app/api/reference/get-post-analytics)) |
| **Get Posting Times** | The best weekdays and hours to post, learned from past posts ([reference](https://docs.mixpost.app/api/reference/get-posting-times)) |
| **Get Best Times** | The next best date and time to post for each account ([reference](https://docs.mixpost.app/api/reference/get-best-posting-times)) |

Analytics periods and dates are UTC days, and a custom range may span at most 366 days. Posting times and best times are given in the requested timezone.

### 🖼️ Media
| Operation | Description |
|-----------|-------------|
| **Upload** | Upload images or videos, optionally filed into a folder and with alt text |
| **Get** | Retrieve a specific media file by UUID |
| **Get Many** | List media files, filtered by folder, type, keyword, usage or favourites |
| **Update** | Update a media file's name, alt text, or the folder it is filed in |
| **Delete** | Delete media files by ID or UUID, up to 500 per request |

### 📁 Media Folders
| Operation | Description |
|-----------|-------------|
| **Create** | Create a folder, at the root or inside another |
| **Get Many** | Retrieve the whole folder tree, with parents and file counts |
| **Update** | Rename a folder or move it under another |
| **Delete** | Delete a folder, keeping or deleting the files inside it |

### @ Mentions
| Operation | Description |
|-----------|-------------|
| **Get** | Retrieve a specific mention by UUID |
| **Get Many** | Find the people and pages saved in your workspace, by the start of a name or handle |

To mention someone in a post, take the `reference` from **Mention → Get Many** and write `{{mention:<reference>}}` in the post's **Body**:

```
Thanks {{mention:42}} for the support!
```

If **Body** is in Expression mode, write the token as a string so n8n does not read it as an expression:

```
{{ "Thanks {{mention:" + $json.reference + "}} for the support!" }}
```

Each identity carries a `status`: `verified` is a real mention of a confirmed profile, `unverified` is a typed handle that works if it is correct, and `text_only` publishes only the name. A network with no identity also gets only the name.

Mentions are added from the post editor in Mixpost.

### 🏷️ Tags
| Operation | Description |
|-----------|-------------|
| **Create** | Create a new tag with name and color |
| **Get** | Retrieve a specific tag by UUID |
| **Get Many** | List all tags in your workspace |
| **Update** | Update tag properties (name, color) |
| **Delete** | Delete a tag from your workspace |

## 🔑 Credentials Setup

### Prerequisites
1. A running Mixpost instance on the latest Mixpost Pro v7 or Mixpost Enterprise v8. Version 1.0 of this node does not support older Mixpost versions.
2. Admin access to generate API tokens

### Steps to Configure

1. **Generate API Token in Mixpost:** 
   - Read the [Mixpost API documentation](https://docs.mixpost.app/api/#generate-a-token) to learn how to generate an API token.
2. **Configure in n8n:**
   - In n8n, go to **Overview** → **Create Workflow**
   - Open nodes panel
   - Search for "Mixpost"
   - Add an **Mixpost** action to your workflow
   - Click on **Credentials** → **Create new credential**
   - Enter the following:
     - **Mixpost URL**: Your Mixpost instance URL with core path (e.g., `https://mixpost.yourdomain.com/mixpost`)
     - **Access Token**: The token you generated in step 1
   - Click **Save**

## 🔧 Workspace UUID

Every operation except **Workspace → Get Many** works in one workspace. Pick it in the **Workspace** field:

- **From List** — choose from the workspaces your access token can reach, searchable by name.
- **By UUID** — paste a UUID, or map one from an expression. Workspace → Get Many returns the `uuid` of each workspace.

## 📊 Supported Social Platforms

Mixpost supports posting to:
- ✅ Facebook Pages
- ✅ X
- ✅ Instagram (Business accounts)
- ✅ Threads
- ✅ LinkedIn (Profiles & Pages)
- ✅ Pinterest
- ✅ TikTok
- ✅ YouTube
- ✅ Google Business Profile
- ✅ Mastodon
- ✅ Bluesky

## ⚙️ Advanced Features

### Pagination
When using "Get Many" operation for **post** or **media** resource, you can control pagination:
- **Per Page Limit**: Set how many results to return per page (default is 50, max is 100)

**Mention → Get Many** has its own **Per Page Limit** (default is 50, max is 100) and a **Page** filter for moving through the results.


### Filtering
Posts can be filtered by:
- **Status**: draft, scheduled, published, failed
- **Approval**: pending approval, changes requested, declined, assigned to me (any of them)
- **Account ID**: Filter by specific social account
- **Tag**: Filter by tag name
- **Page**: Navigate through paginated results

Media can be filtered by:
- **Folder**: A folder UUID, or `root` for files filed in no folder
- **Type**: image, gif, video
- **MIME Types**: Exact MIME types, as a comma-separated list
- **Keyword**: Matches the file name. A search reaches the whole library, so it overrides Folder and Favorite.
- **Usage**: published, scheduled, draft, unused
- **Favorite**: Only the files the token's user has starred
- **Sort**: newest, oldest, name, size

## 🛠️ Development

### Prerequisites
- Node.js 18+
- npm or yarn
- TypeScript knowledge

### Setup Development Environment

```bash
# Clone the repository
git clone https://github.com/inovector/n8n-nodes-mixpost.git
cd n8n-nodes-mixpost

# Install dependencies
npm install

# Build the node
npm run build

# Run in development mode (watch for changes)
npm run dev

# Run linter
npm run lint

# Format code with Prettier
npm run format

# Run tests (if available)
npm test
```

## 📚 Resources

- [n8n Community Nodes Documentation](https://docs.n8n.io/integrations/community-nodes/)
- [Mixpost Documentation](https://docs.mixpost.app)
- [Mixpost API Reference](https://docs.mixpost.app/api)
- [n8n Workflow Examples](https://n8n.io/workflows)
- [Report Issues](https://github.com/inovector/n8n-nodes-mixpost/issues)

## 📄 License

[MIT License](https://github.com/inovector/n8n-nodes-mixpost/blob/master/LICENSE.md)

## 🤝 Support

Need help? Here's how to get support:

1. **Documentation First**: Check the [Mixpost docs](https://docs.mixpost.app)
2. **GitHub Issues**: [Report bugs or request features](https://github.com/inovector/n8n-nodes-mixpost/issues)
3. **Mixpost Community**: Join our community channels for help and discussions:
   - 💬 [Discord Server](https://mixpost.app/discord) - Real-time chat support
   - 🐦 [Facebook Group](https://www.facebook.com/groups/getmixpost) - Latest updates and announcements
4. **n8n Community**: Ask in the [n8n community forum](https://community.n8n.io)

## 🎯 Contributing

We welcome contributions! Here's how you can help:

### Ways to Contribute
- 🐛 Report bugs
- 💡 Suggest new features
- 📝 Improve documentation
- 🔧 Submit pull requests

### Development Workflow

1. **Fork** the repository
2. **Clone** your fork: `git clone https://github.com/YOUR_USERNAME/n8n-nodes-mixpost.git`
3. **Create** a feature branch: `git checkout -b feature/amazing-feature`
4. **Make** your changes and test thoroughly
5. **Commit** with clear messages: `git commit -m 'Add amazing feature'`
6. **Push** to your fork: `git push origin feature/amazing-feature`
7. **Open** a Pull Request with a detailed description

### Code Standards
- Follow existing code style
- Update documentation as needed
- Run `npm run format` & `npm run lint`  before submitting

## 🙏 Acknowledgments

- The n8n team for the amazing workflow automation platform
- The Mixpost team behind the coolest self-hosted social media management tool
- All contributors who help improve this node

---

**Made with ❤️ by [Inovector](https://inovector.com)**

*Star ⭐ this repository if you find it helpful!*