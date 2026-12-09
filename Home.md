---
banner: "![[Home-1796796113131.webp]]"
banner-height: 280
banner-radius: 16
banner-fade: -75
banner-x: 50
banner-y: 50
cssclasses:
  - homepage
---

<div class="home-welcome">Welcome to your vault.</div>

<div class="home-brand"><i class="home-logo" aria-hidden="true"></i><span>Obsidian</span></div>

```embedded-omnisearch
```

`BUTTON[home-new-note]` `BUTTON[home-open-note]` `BUTTON[home-daily-note]` `BUTTON[home-command]` `BUTTON[home-settings]`

```meta-bind-button
label: New note
icon: file-plus
style: plain
class: home-action
id: home-new-note
hidden: true
actions:
  - type: command
    command: file-explorer:new-file
```

```meta-bind-button
label: Open note
icon: folder-open
style: plain
class: home-action
id: home-open-note
hidden: true
actions:
  - type: command
    command: switcher:open
```

```meta-bind-button
label: Daily note
icon: calendar-days
style: plain
class: home-action
id: home-daily-note
hidden: true
actions:
  - type: command
    command: daily-notes
```

```meta-bind-button
label: Commands
icon: terminal
style: plain
class: home-action
id: home-command
hidden: true
actions:
  - type: command
    command: command-palette:open
```

```meta-bind-button
label: Settings
icon: settings
style: plain
class: home-action
id: home-settings
hidden: true
actions:
  - type: command
    command: app:open-settings
```

`BUTTON[moc-projects]` `BUTTON[moc-optics]` `BUTTON[moc-knowledge]` `BUTTON[moc-writing]`

```meta-bind-button
label: 项目管理
icon: layers
style: plain
class: home-moc moc-projects
id: moc-projects
hidden: true
action:
  type: open
  link: "[[项目管理]]"
```

```meta-bind-button
label: 光学工程
icon: scan-eye
style: plain
class: home-moc moc-optics
id: moc-optics
hidden: true
action:
  type: open
  link: "[[光学工程]]"
```

```meta-bind-button
label: 知识库
icon: book-open
style: plain
class: home-moc moc-knowledge
id: moc-knowledge
hidden: true
action:
  type: open
  link: "[[知识库.md]]"
```

```meta-bind-button
label: 创作
icon: pen-line
style: plain
class: home-moc moc-writing
id: moc-writing
hidden: true
action:
  type: open
  link: "[[创作]]"
```

> [!home-dashboard]
>
> > [!home-recent] Recently edited
> >
> > ```base
> > filters:
> >   and:
> >     - file.ext == "md"
> >     - file.path != "Home.md"
> >     - file.path != "README.md"
> > views:
> >   - type: list
> >     name: Recent
> >     limit: 5
> >     order:
> >       - file.name
> >     sort:
> >       - property: file.mtime
> >         direction: DESC
> > ```
>
> > [!home-todo] Todo
> >
> > ```tasks
> > not done
> > sort by priority
> > sort by due
> > limit 5
> > hide toolbar
> > hide task count
> > hide backlink
> > hide edit button
> > hide due date
> > hide priority
> > ```
