# Markdown  TIL Template

 ###### Last updated: 4&bull;12&bull;2026

---

 Wow isn't this so **fun?** Come click this [link]() for me!<br><br> I think ***I'll*** keep *learning!*

> ## blockquote
>
> - can do many things
>
 > This is a silly little blockquote. I look like this!
 >
 > I can have multiple paragraphs too...
 >
 >> I can even have nested paragraphs! See?

## Lists

- First
    - 1\.2
- Second

1. Third
    - 3\.1
2. Fourth

    <html>
        <head>
            <title>Test</title>
        </head>
    </html>

Code usually indented / tabbed

`Use backticks to enclose code`

## Task Lists

- [ ] todo
- [x] done

~~Also strikethrough~~

## Using Images

![Github Basic README.md File](images/md.png)

## Reference-style Links

Display inline, but store URL somewhere else to keep text easy to read [see here.][1]

[1]: https://www.markdownguide.org/basic-syntax/

## Footnotes

Keep referenced item at bottom of page!

text[^1]
[^1]: note

## Tables

Use colons in seperator to align

| Introduction | Response |
|:---:||:---:|
| Hello! | Hey! |
| What's up? | Nothing much. |
| Holla! | 안녕! |

## Diagrams and Math

Label code block as mermaid for flowchart/sequence diagram, use LR for horizontal and TD for vertical

```mermaid
graph LR
    kubectl --> API[API server] --> etcd
```

```mermaid
graph TD
    kubectl --> API[API server] --> etcd
```

Label code block as diff to easily show fixes and changes with - and +

```diff
    spec:
        containers:
        - name: nginx
-            image: nginx:doesnotexist
+            image: nginx
```

Surround inline math with $ for the fancy look, or 2 for a block

$x^2$
$$4x^2+5x-3=0$$

## Callout Boxes (Alerts)

Have a specific thing stand out by reason, > [!TYPE] /n > your text

> [!NOTE]
> Useful info.

> [!WARNING]
> Never commit kubeconfig!

> [!CAUTION]
> Don't trust strangers!

> [!TIP]
> Always stay organized.

> [!IMPORTANT]
> Take a shower at least every other day.

## Limited HTML

Collapsible sections, use details -> summary (open and closed), put hidden content after summary and before details ends

<details><summary>Click Me!</summary>hidden content</details>

Centering (align="center") and sizing (width/height="n")

<p align="center">I'm cool yeah.</p>
<img src="/design-web/images/md.png" width = "200">

Keyboard keys with kbd opening and closing tags

<kbd>Ctrl</kbd> <kbd>C</kbd> + <kbd>Ctrl</kbd><kbd>V</kbd>

Light and dark versions of images based on user's browser theme

```
<picture>
    <source media="(prefers-color-scheme: dark)", srcset="...">
    <source media="(prefers-color-scheme: light)", srcset="...">
    <img alt="..." src="...">
</picture>
```

## Priorities

### Skills/Portfolio

1. Install OrbStack
    - k9s for visual cluster events
    - Start with one Ubuntu machine, then eventually add two more
    - kubectl to talk to clusters
    - kind (Kubernetes In Docker) to create cluster in Docker containers
<br>

2. Start learning Kubernetes 
    - ~~The Illustrated Children's Guide to Kubernetes~~
    - TechWorld with Nana
    - [Kubernetes Docs](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
<br>

3. Look into contributing to Vitess       
    - examples/
    - the operator
    - VTAdmin
    - General cleanup in the main repo
<br>

4. Learn C#? meh
5. Learn more networking/security
    - [Julia Evan's zines](https://wizardzines.com)
<br>

6. Learn Linux terminal commands
7. Learn Wireshark..
8. Start trying to write YAML files

### Career
1. draft CV for mongoDB application
2. Work on resume
3. Update LinkedIn
4. Look at NVIDIA internships 

#### Interesting things learned (Kubernetes)

Kubernetes uses labels as nametags to identify things -> query based off of of them, but use is open-ended

Namespaces function as grouping mechanisms, provides a degree of isolation from other parts of the cluster

**^ combine into labels-namespaces.md**

Every action in Kubernetes goes through the API server on the control plane

Services tell environment what services application provides, IP and ports remain the same.

Volumes represent locations where containers can access & store information
    - Looks as part of the local filesystem to app

**^ combine into services-volumes.md**

#### Using k9s

`:pods + 0` = show all namespaces (system pods)
    - CoreDNS
    - etcd kind (stores entire state of cluster in db)
    - kindnet (kind's built-in verion of a CNI plugin -> gives every pod an IP address and routes traffic)
    - kube API server, controller manager, proxy, scheduler
    - local path storage

**^ combine into kube-system-pods.md**

#### Using linux cmd tools

grep = standard mac/linux tool to filter text, showing only line that contains a pattern, need to use bar to send one command's output into next



