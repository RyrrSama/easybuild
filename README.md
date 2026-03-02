# EasyBuild Learning Resources

Welcome! This folder contains a complete guide to learning EasyBuild, from beginner to intermediate level.

## 📚 Learning Path

Follow these guides **in order** to progressively build your EasyBuild skills:

### 1. **[01_GETTING_STARTED.md](01_GETTING_STARTED.md)** ⭐ Start here
Learn what EasyBuild is and why it matters. Includes installation instructions and core concepts.

**Topics:**
- What is EasyBuild?
- Why use it (reproducibility, consistency, automation)
- Core concepts (easyconfigs, easyblocks, toolchains, modules)
- Basic installation options
- Standard workflow

**Time:** 20 minutes
**Outcome:** Understand EasyBuild fundamentals

---

### 2. **[02_EASYCONFIG_BASICS.md](02_EASYCONFIG_BASICS.md)** - Basic Writing
Learn to write your first easyconfig file with step-by-step examples.

**Topics:**
- Easyconfig file structure
- Key variables (name, version, toolchain, sources)
- Common easyblock types (ConfigOpts, CMakeMake, PythonPackage)
- Build systems and how they work
- Sanity checks
- Working example: Building Python

**Time:** 30 minutes
**Outcome:** Write a simple easyconfig from scratch

---

### 3. **[03_EASYCONFIG_ADVANCED.md](03_EASYCONFIG_ADVANCED.md)** - Advanced Techniques
Master advanced easyconfig features for complex software packages.

**Topics:**
- Complex and conditional dependencies
- Patches and source modifications
- Extensions (sub-packages)
- Hooks and callbacks
- Version variables and templating
- Performance tuning
- Real-world example: HDF5

**Time:** 45 minutes
**Outcome:** Handle complex build scenarios

---

### 4. **[04_EXAMPLES/](04_EXAMPLES/)** - Real Examples
Study working easyconfigs for different software types:

- **[Hello-2.10.eb](04_EXAMPLES/Hello-2.10.eb)** - Simple GNU Autotools (ConfigOpts)
- **[zlib-1.2.11.eb](04_EXAMPLES/zlib-1.2.11.eb)** - CMake-based build
- **[OpenSSL-1.1.1k.eb](04_EXAMPLES/OpenSSL-1.1.1k.eb)** - Custom configure script
- **[numpy-1.21.3.eb](04_EXAMPLES/numpy-1.21.3.eb)** - Python package with pip

**How to use:**
1. Read one example easyconfig
2. Understand each line
3. Modify it for your own software
4. Test with `eb example.eb --dry-run`

**Time:** Variable (15+ minutes per example)
**Outcome:** Recognize patterns in real easyconfigs

---

### 5. **[05_BEST_PRACTICES.md](05_BEST_PRACTICES.md)** - Do's and Don'ts
Learn professional standards for writing production-ready easyconfigs.

**Topics:**
- Version management and pinning
- Naming conventions
- Security with checksums
- Comprehensive sanity checking
- Dependency best practices
- Parallel building
- Common pitfalls and how to avoid them
- Testing strategies

**Time:** 30 minutes
**Outcome:** Write professional, maintainable easyconfigs

---

### 6. **[06_EXERCISES.md](06_EXERCISES.md)** 🎯 Hands-On Practice
Work through 10 practical exercises to put your knowledge into action.

**Exercises:**
1. Inspect an existing easyconfig
2. **Create wget easyconfig** - Apply what you've learned
3. Understand toolchains and versions
4. Master template variable expansion
5. Map dependency chains
6. Test easyconfigs
7. Fix build failures
8. Apply patches
9. Write sanity checks
10. **Build a real package** - Final challenge

**Time:** 2-4 hours (do one exercise at a time)
**Outcome:** Gain hands-on experience with real-world scenarios

---

### 7. **[07_QUICK_REFERENCE.md](07_QUICK_REFERENCE.md)** - Cheat Sheet
Quick reference for commands, variables, and common patterns.

**Use this when you need to:**
- Remember a command syntax
- Check what a template variable expands to
- Look up easyblock options
- Find environment variable examples
- Review dependency formats

**Time:** Lookup only (2-5 minutes per query)
**Outcome:** Fast answers without reading full guides

---

### 8. **[08_TROUBLESHOOTING.md](08_TROUBLESHOOTING.md)** 🔧 Debugging
Comprehensive guide for fixing build failures and common issues.

**Covers:**
- Library not found errors
- Missing dependencies
- Compiler not found
- Permission denied errors
- Module loading issues
- Runtime library errors
- Debugging commands and techniques

**Time:** On-demand (5-30 minutes per issue)
**Outcome:** Solve problems independently

---

## 🚀 Quick Start (5 Minutes)

If you're in a hurry:

1. Read **01_GETTING_STARTED.md** - What is EasyBuild?
2. Look at [Hello-2.10.eb](04_EXAMPLES/Hello-2.10.eb) - Simplest example
3. Read relevant section in **07_QUICK_REFERENCE.md**
4. Try: `eb Hello-2.10.eb --dry-run`

## 🎓 Full Learning Track (4-6 Hours)

Complete path for deep understanding:

1. Read all 5 markdown guides sequentially (2 hours)
2. Study 4 examples in detail (1 hour)
3. Complete exercises 1-5 (1 hour)
4. Complete exercises 6-10 with real builds (1-2 hours)
5. Reference guides 6-8 as needed

## 📖 File Organization

```
easy_build/
├── README.md (you are here)
├── 01_GETTING_STARTED.md          ← Start here
├── 02_EASYCONFIG_BASICS.md        ← Write first easyconfig
├── 03_EASYCONFIG_ADVANCED.md      ← Complex builds
├── 04_EXAMPLES/                    ← Real easyconfigs to study
│   ├── Hello-2.10.eb
│   ├── zlib-1.2.11.eb
│   ├── OpenSSL-1.1.1k.eb
│   └── numpy-1.21.3.eb
├── 05_BEST_PRACTICES.md           ← Production standards
├── 06_EXERCISES.md                ← 10 hands-on exercises
├── 07_QUICK_REFERENCE.md          ← Cheat sheet (bookmark this!)
└── 08_TROUBLESHOOTING.md          ← When things break
```

## 🎯 Learning Goals

After completing this guide, you'll be able to:

- ✅ Understand what EasyBuild is and why it's useful
- ✅ Write easyconfigs for simple software packages
- ✅ Handle complex builds with multiple dependencies
- ✅ Apply patches and customizations
- ✅ Write comprehensive sanity checks
- ✅ Debug build failures independently
- ✅ Follow professional best practices
- ✅ Contribute to the EasyBuild community (optional)

## 💡 Tips for Success

1. **Read sequentially** - Each section builds on previous ones
2. **Do exercises** - Don't skip them, hands-on practice is essential
3. **Make mistakes** - It's the best way to learn debugging
4. **Use quick reference** - Keep guide #7 handy while working
5. **Refer to troubleshooting** - Use guide #8 when stuck
6. **Inspect real easyconfigs** - `eb --search` shows what's available
7. **Read official docs** - Once comfortable, check https://easybuild.readthedocs.io/

## 📞 Getting Help

**While learning:**
- Reread the relevant section
- Check [07_QUICK_REFERENCE.md](07_QUICK_REFERENCE.md)
- Look at similar example in [04_EXAMPLES/](04_EXAMPLES/)

**When stuck:**
- Check [08_TROUBLESHOOTING.md](08_TROUBLESHOOTING.md) first
- Review your easyconfig syntax
- Check build logs: `tail -f ~/.local/easybuild/logs/*.log`

**Community resources:**
- GitHub: https://github.com/easybuilders/easybuild
- Docs: https://easybuild.readthedocs.io/
- Examples: https://github.com/easybuilders/easybuild-easyconfigs/ (thousands of real easyconfigs)
- Gitter chat: https://gitter.im/hpcugent/easybuild

## 🔗 External Resources

### Official
- **EasyBuild Documentation**: https://easybuild.readthedocs.io/
- **GitHub Repository**: https://github.com/easybuilders/easybuild
- **Easyconfigs Repository**: https://github.com/easybuilders/easybuild-easyconfigs/

### Community
- **Twitter**: @EasyBuildHQ
- **Gitter Chat**: https://gitter.im/hpcugent/easybuild
- **Mailing List**: https://lists.ugent.be/wws/info/easybuild

### Related Tools
- **Modules**: lmod (Lua-based module system)
- **HPC Clusters**: Slurm, PBS, (job schedulers EasyBuild works with)
- **Package Managers**: spack, conda (alternatives)

## ❓ FAQ

**Q: Do I need to install EasyBuild to learn it?**
A: No, but it helps! You can read and write easyconfigs first, then install when you're ready.

**Q: What if I'm new to HPC/Linux?**
A: Guides assume basic Linux knowledge. Review Linux basics first, then EasyBuild.

**Q: How long does it take to learn EasyBuild?**
A: Basics: 1-2 hours. Intermediate: 4-6 hours. Mastery: 20+ hours through practice.

**Q: Can I contribute easyconfigs?**
A: Yes! Check [05_BEST_PRACTICES.md](05_BEST_PRACTICES.md) and the contribution section in official docs.

**Q: What about Windows/Mac?**
A: EasyBuild runs on Linux. For Windows/Mac, use WSL (Windows Subsystem for Linux) or Docker.

---

## 📊 Progress Tracking

Mark your progress as you learn:

- [ ] Read 01_GETTING_STARTED.md
- [ ] Read 02_EASYCONFIG_BASICS.md
- [ ] Read 03_EASYCONFIG_ADVANCED.md
- [ ] Study examples in 04_EXAMPLES/
- [ ] Read 05_BEST_PRACTICES.md
- [ ] Complete Exercise 1-5 (06_EXERCISES.md)
- [ ] Complete Exercise 6-10 (06_EXERCISES.md)
- [ ] Build your first real package
- [ ] Fix a build failure using 08_TROUBLESHOOTING.md
- [ ] Write a professional easyconfig following best practices

You've completed EasyBuild fundamentals! 🎉

---

## Next Steps After Learning

1. **Install EasyBuild** on your system/cluster
2. **Search for your software**: `eb --search mypackage`
3. **Build what you need**: `eb MyPackage-version.eb`
4. **Create module sets** for your organization
5. **Contribute back** to the community if you create good easyconfigs

---

**Happy Building! 🚀**

Questions? Start with the guide, example, or troubleshooting section relevant to your question. If still stuck, check the official documentation or community resources.
