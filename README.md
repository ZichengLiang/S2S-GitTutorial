# Git First Year Challenge.

Welcome! This is a hands-on tutorial to help you learn Git from scratch, co-authored by Zicheng and Claude.

**💡 Tip:** If you're using VSCode, turn on Preview mode (top-right, book with magnifying glassicon) for better readability.

---

## What Problem Does Git Solve?

Imagine working on a paper or group project:
- **Problem 1:** "The version from 3 days ago was better, but I already deleted it!"
- **Problem 2:** Multiple people editing the same file, accidentally overwriting each other's work

**Without Git:**
```
my_paper.doc
my_paper_v2.doc
my_paper_v3_final.doc
my_paper_v3_final_ACTUALLY_FINAL.doc
my_paper_v3_final_ACTUALLY_FINAL_for_real_this_time.doc
```

**With Git:**
- 📸 Save snapshots of your work anytime (commits)
- ⏰ Travel back to any previous version
- 👥 Collaborate without overwriting each other
- 💾 Takes minimal storage space

### Analogy: Git is Like a Video Game Save System

- **Save progress** → `git commit`
- **Load old save** → `git checkout` / `git reset`
- **Multiple save files** → branches
- **Combine progress** → `git merge`

---

## How Git Works: The Mental Model

Git has **three special places** for your files:

| Place | What It Is | Analogy |
|-------|-----------|---------|
| **Working Directory** | Files you see and edit | Your desk |
| **Staging Area** | Files marked "ready to save" | A "to-file" box |
| **Repository** | Permanent saved snapshots | Filing cabinet |

**Workflow:**
```
Working Directory  →  Staging Area  →  Repository
   (edit files)     (git add)         (git commit)
```

**Why have a Staging Area?** To choose exactly what to save, even if you changed 10 files but only want to commit 3.

---

## Getting Started

### 1. Install Git

**macOS:**
```bash
git --version
# If not installed, macOS will prompt you to install
```

**Windows:**
- Download from https://git-scm.com/download/win
- Run installer with default settings
- Open "Git Bash"

**Linux:**
```bash
sudo apt-get update && sudo apt-get install git
```

### 2. Clone This Repository

```bash
git clone https://github.com/ZichengLiang/S2S-GitTutorial.git
cd S2S-GitTutorial
```

---

## Exercises

Each exercise has a detailed guide in the `/exercises` folder:

| Exercise | What You'll Learn | Guide |
|----------|-------------------|-------|
| **Exercise 1** | `add`, `commit`, `status`, `log` | [exercises/GUIDE_1_add_commit.md](exercises/GUIDE_1_add_commit.md) |
| **Exercise 2** | `checkout`, `reset`, `diff` | [exercises/GUIDE_2_checkout_reset.md](exercises/GUIDE_2_checkout_reset.md) |
| **Exercise 3** | `branch`, `switch`, `merge` | [exercises/GUIDE_3_branch_merge.md](exercises/GUIDE_3_branch_merge.md) |
| **Extra** | GitHub Pull Requests | [exercises/GUIDE_4_pull_requests.md](exercises/GUIDE_4_pull_requests.md) |

**Start with Exercise 1** and work through them in order!

---

## More Learning Resources

**🎮 Learn Git Branching** - Interactive visual game:
- https://learngitbranching.js.org/
- See exactly what each Git command does
- Highly recommended!

**🔨 [Gitlet Project](https://sp21.datastructur.es/materials/proj/proj2/proj2)** - Build your own Git (advanced):
- Understand how Git works under the hood
- Great for deepening your knowledge
- I did this in year 1 summer, and I learned a lot. 

---

## Need Help?

1. Read the error message carefully (Git usually tells you what's wrong)
2. Try `git status` to see what state you're in
3. Search online: "git [your problem]"
4. Email: liangzi@tcd.ie
5. Open a GitHub issue in this repository

---

## License

MIT License - See [LICENSE](LICENSE) file for details.
