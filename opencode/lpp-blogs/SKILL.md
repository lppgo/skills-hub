---
name: lpp-blogs
description: Use when creating or converting blog posts for /root/proj/lppgo.github.io into a specified content/post subdirectory and matching that folder's existing article format
---

# LPP Blogs

## Overview

This is the reusable `lpp_blogs` workflow for `/root/proj/lppgo.github.io`.

**Core principle:** Save to the exact target path, but learn formatting from the destination folder before writing anything.

## When to Use

- Creating a new post under `/root/proj/lppgo.github.io/content/post/`
- Converting URLs, webpages, notes, docs, or pasted source material into a blog post
- Saving into a user-specified topic folder such as `content/post/Golang/` or `content/post/Database/`
- Matching the local format of that folder instead of forcing one global template

## Required Inputs

Collect or confirm:
- target subdirectory under `content/post/`
- output filename
- source material: URL, webpage, notes, markdown, document, or pasted text
- optional framing if the source is ambiguous

If the user already gave these, do not ask again.

## Workflow

1. Build the exact output path under `/root/proj/lppgo.github.io`.
2. Read 2-3 nearby articles in the same destination folder before drafting.
3. Infer the local filename pattern, front matter fields, title treatment, heading style, and body structure from those files.
4. Read or fetch the user-provided source material.
5. Rewrite the material into the destination folder's local style.
6. Save the new article exactly at the requested path.
7. Verify the saved file exists and notify the user to preview it.

## Formatting Rules

- Destination-folder examples are the source of truth.
- Do not force one universal article template across all `content/post/*` folders.
- Reuse local filename conventions when they are clear, including numeric prefixes when present.
- Reuse front matter patterns seen nearby, commonly `title`, `author`, `date`, `lastmod`, `tags`, `categories`, and `keywords`.
- Use centered HTML title blocks, numbered headings, TOC markers, tables, bullets, and code fences only when they fit the destination folder's existing style.
- Preserve the substance of the source material, but rewrite the structure and presentation to match the local post format.

## Common Mistakes

- Writing the article before reading nearby files in the target folder
- Copying the source article structure verbatim instead of adapting it
- Saving into the wrong topic directory
- Inventing front matter fields that nearby posts do not use
- Claiming the article was saved without verifying the exact path

## Output

Return:
- final saved file path
- brief note on the formatting basis used, such as how many nearby files were read
- short summary of what source material was converted
- explicit reminder to preview with `hugo server -D`
- optional reminder to run `hugo` or `hugo --gc --minify --cleanDestinationDir` when a full build check is needed

## Example Invocations

- `用 lpp-blogs，目标目录 content/post/Golang，文件名 038_Go日志实践.md，把这个 URL https://example.com/article 转成符合当前目录格式的博客并保存。`
- `用 lpp-blogs，目标目录 content/post/Python，文件名 022_uv进阶使用.md，把我下面这段笔记整理成符合当前目录文章格式的博客并保存。`
- `用 lpp-blogs，目标目录 content/post/Database，文件名 002_PostgreSQL索引入门.md，把本地资料 /tmp/postgres-notes.md 转成符合当前目录格式的博客并保存。`
