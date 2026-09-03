# CTF Writeups Vault Guide

Welcome to your restructured CTF Writeups directory! This guide will help you understand the new structure and how to seamlessly create new writeups using your templates while keeping your Obsidian graph view beautifully connected.

## 📂 Directory Structure

Your vault is now structured to keep everything organized by category:

```text
CTF_Writeups/
├── 02_Completed_CTFs/
│   ├── Binary Exploitation/
│   ├── Cryptography/
│   ├── Forensics/
│   ├── General/
│   ├── Reverse Engineering/
│   └── Web Exploitation/
├── 04_Templates/
│   ├── Binary Exploitation.md
│   ├── Cryptography.md
│   └── ... (etc)
└── README.md (This guide)
```

Each category inside `02_Completed_CTFs/` contains an "Index Note" (e.g., `Web Exploitation.md`). These act as the central hub for that specific category.

## 🔗 The "Link Thing" (How Templates Now Connect)

Previously, your templates used a raw string for the category (e.g., `category: "Web"`). Obsidian doesn't automatically link this to a folder. 

I've updated your templates so the frontmatter now uses an Obsidian wikilink. For example:
```yaml
category: "[[Web Exploitation]]"
```

**Why this is awesome:**
1. **Graph View:** Every time you use a template, the new writeup will automatically point to the `Web Exploitation` index note. This connects all your notes into clusters in your Graph View.
2. **Dataview:** The body of your templates uses `=this.category`. Because the category is now a link, Dataview will render it as a clickable link in reading mode.

## 🚀 Workflow: Creating a New Writeup

1. **Create a Note:** Create a new `.md` file inside the appropriate category folder (e.g., `02_Completed_CTFs/Web Exploitation/`).
2. **Apply Template:** Insert the corresponding template (e.g., the `Web Exploitation.md` template).
3. **Fill the Frontmatter:** 
   - Fill in the `title`, `ctf`, `points`, `difficulty`, etc.
   - Leave the `category` as it is (it's already linked properly!).
4. **Write!** Fill out the Recon, Code Review, and Exploitation sections. 

Happy Hacking! 🚩
