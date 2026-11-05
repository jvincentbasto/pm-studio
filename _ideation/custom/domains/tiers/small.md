# Small Scale Domains - Features

## Blog

```mermaid
flowchart TD
  Root[Features]

  Root --> Authors
  Root --> Readers
  
  Authors --> Profiles
  Authors --> Posts
  Authors --> Series
  Authors --> Newsletters
  Profiles ~~~ Posts ~~~ Series ~~~ Newsletters

  Posts --> Drafts
  Posts --> Revisions
  Posts --> Metadata
  Posts --> Comments
  Posts --> Reactions
  Drafts ~~~ Revisions ~~~ Metadata ~~~ Comments ~~~ Reactions

  Readers --> Subscriptions
  Readers --> Bookmarks
  Readers --> Feeds
  Readers --> Comments

  Comments --> Moderation
  Subscriptions ~~~ Bookmarks ~~~ Feeds ~~~ Comments

```

```mermaid
flowchart TD
  Root[Core]

  Root --> Fnd[Core Foundation]
  Root --> Utils[Standard Utilities]
  Root --> Ops[Operational Tracking]
  Root --> Ext[Optional Extensions]

  Fnd --> Usermanagement
  Fnd --> Authentication
  Fnd --> Authorization
  UserManagement ~~~ Authentication ~~~ Authorization

  Utils --> Taxonomies
  Utils --> FileManagement
  Utils --> Notifications
  Utils --> Configuration
  Utils --> Billing
  Taxonomies ~~~ FileManagement ~~~ Notifications ~~~ Configuration ~~~ Billing

  Ops --> Engagement
  Ops --> Search
  Ops --> Audit
  Engagement ~~~ Search ~~~ Audit

  Ext --> Scheduling
  Ext --> Integrations
  Ext --> Localization
  Scheduling ~~~ Integrations ~~~ Localization

```

## Knowledge Base / Documentation

```mermaid
flowchart TD
  Root[Features]

  Root --> Spaces

  Spaces --> Collections
  Spaces --> Articles
  Spaces --> Contributors
  Collections ~~~ Articles ~~~ Contributors

  Collections --> FAQs
  Collections --> Articles
  FAQs ~~~ Articles

  Articles --> Drafts
  Articles --> Templates
  Articles --> Versions
  Articles --> Revisions
  Articles --> Links
  Articles --> Comments
  Articles --> Feedback
  Drafts ~~~ Templates ~~~ Versions ~~~ Revisions ~~~ Links ~~~ Comments ~~~ Feedback

```

```mermaid
flowchart TD
  Root[Core]

  Root --> Fnd[Core Foundation]
  Root --> Utils[Standard Utilities]
  Root --> Ops[Operational Tracking]
  Root --> Ext[Optional Extensions]

  Fnd --> Organizations
  Fnd --> UserManagement
  Fnd --> Authorization
  Organizations ~~~ UserManagement ~~~ Authorization

  Utils --> Taxonomies
  Utils --> FileManagement
  Utils --> Notifications
  Taxonomies ~~~ FileManagement ~~~ Notifications

  Ops --> Search
  Ops --> Engagement
  Ops --> Audit
  Search ~~~ Engagement ~~~ Audit

  Ext --> Localization
  Ext --> Scheduling
  Ext --> DataGovernance[Data-Governance]
  Localization ~~~ Scheduling ~~~ DataGovernance
  
```

## Forum / Community

```mermaid
flowchart TD
  Root[Features]

  Root --> Communities
  
  Communities --> Forums
  Communities --> Members
  Communities --> Rules
  Communities --> Moderation
  Forums ~~~ Members ~~~ Rules ~~~ Moderation

  Members --> Profiles
  Members --> Reputation
  Members --> Feeds
  Members --> Bookmarks
  Profiles ~~~ Reputation ~~~ Feeds ~~~ Bookmarks

  Forums --> Threads

  Threads --> Posts
  Threads --> Polls
  Threads --> Pins
  Threads ~~~ Posts ~~~ Polls ~~~ Pins

  Posts --> Comments
  Posts --> Solutions
  Posts --> Votes
  Posts --> Reactions
  Posts --> Mentions
  Posts --> Reports
  Comments ~~~ Solutions ~~~ Votes ~~~ Reactions ~~~ Mentions ~~~ Reports

  Reports --> Moderation
  Votes --> Reputation
  Solutions --> Reputation

```

```mermaid
flowchart TD
  Root[Core]

  Root --> Fnd[Core Foundation]
  Root --> Utils[Standard Utilities]
  Root --> Ops[Operational Tracking]
  Root --> Ext[Optional Extensions]

  Fnd --> UserManagement
  Fnd --> Authentication
  Fnd --> Authorization
  Fnd --> Security
  UserManagement ~~~ Authentication ~~~ Authorization ~~~ Security

  Utils --> Notifications
  Utils --> Taxonomies
  Utils --> FileManagement
  Utils --> Configuration
  Notifications ~~~ Taxonomies ~~~ FileManagement ~~~ Configuration

  Ops --> Engagement
  Ops --> Search
  Ops --> Audit
  Engagement ~~~ Search ~~~ Audit

  Ext --> Integrations
  Ext --> DataGovernance[Data-Governance]
  Integrations ~~~ DataGovernance
  
```

## Social Media

```mermaid
flowchart TD
  Root[Features]

  Root --> Profiles

  Profiles --> Follows
  Profiles --> Blocks
  Profiles --> Mutes
  Profiles --> Feeds
  Profiles --> Bookmarks
  Follows ~~~ Blocks ~~~ Mutes ~~~ Feeds ~~~ Bookmarks

  Profiles --> Posts
  Profiles --> Stories
  Profiles --> Pages
  Profiles --> Groups
  Profiles --> Threads
  Posts ~~~ Stories ~~~ Pages ~~~ Groups ~~~ Threads

  Posts --> Polls
  Posts --> Hashtags
  Posts --> Reactions
  Posts --> Comments
  Posts --> Mentions
  Posts --> Shares
  Posts --> Reports
  Polls ~~~ Hashtags ~~~ Reactions ~~~ Comments ~~~ Mentions ~~~ Shares ~~~ Reports

  Threads --> Messages
  Reports --> Moderation
  Messages ~~~ Moderation

```

```mermaid
flowchart TD
  Root[Core]

  Root --> Fnd[Core Foundation]
  Root --> Utils[Standard Utilities]
  Root --> Ops[Operational Tracking]
  Root --> Ext[Optional Extensions]

  Fnd --> UserManagement
  Fnd --> Authentication
  Fnd --> Authorization
  Fnd --> Security
  UserManagement ~~~ Authentication ~~~ Authorization ~~~ Security

  Utils --> FileManagement
  Utils --> Notifications
  Utils --> Taxonomies
  Utils --> Configuration
  FileManagement ~~~ Notifications ~~~ Taxonomies ~~~ Configuration

  Ops --> Engagement
  Ops --> Search
  Ops --> Audit
  Engagement ~~~ Search ~~~ Audit

  Ext --> Scheduling
  Ext --> Integrations
  Ext --> DataGovernance[Data-Governance]
  Scheduling ~~~ Integrations ~~~ DataGovernance

```
