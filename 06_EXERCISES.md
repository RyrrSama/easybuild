# EasyBuild Hands-On Exercises

Complete these exercises to practice EasyBuild skills!

## Exercise 1: Inspect an Existing Easyconfig

### Task
Look at the example easyconfigs in `04_EXAMPLES/` and understand their structure.

### Steps
1. Open `04_EXAMPLES/Hello-2.10.eb`
2. Answer these questions:
   - What easyblock is used? Why?
   - What are the dependencies?
   - What sanity checks are performed?
   - What environment variables are set?

### Expected Output
```
Easyblock: ConfigOpts (for GNU Autotools)
Dependencies: None
Sanity checks: Verify hello binary exists and can run
Env vars: None explicitly set (standard GNU behavior)
```

---

## Exercise 2: Create Your First Easyconfig

### Task
Write an easyconfig for the `wget` command-line utility.

### Hints
- It uses GNU Autotools (ConfigOpts)
- Homepage: http://www.gnu.org/software/wget/
- Download URL: https://ftp.gnu.org/gnu/wget/wget-1.21.1.tar.gz
- Checksums can be found on the official website
- It depends on OpenSSL
- Main binary: `bin/wget`

### Steps
1. Create a new file: `wget-1.21.1.eb`
2. Copy the structure from `Hello-2.10.eb`
3. Modify for wget:
   - Update name, version, homepage, description
   - Update sources and checksums
   - Add OpenSSL as a dependency
   - Update sanity checks for wget binary
4. Test your easyconfig (see Exercise 6)

### Challenge
What additional dependencies might wget need? Research and add them.

---

## Exercise 3: Understanding Toolchains

### Task
Understand what GCCcore-11.2.0 means and why toolchains matter.

### Questions
1. What does GCCcore mean?
   - Answer: GCC + core utilities (no MPI, BLAS, LAPACK)

2. What is version 11.2.0?
   - Answer: GCC version 11.2.0 release

3. Why specify a toolchain?
   - Answer: Ensures reproducibility and compatibility

4. What other toolchains exist?
   - Answer: foss, intel, CUDA, etc.

### Research Task
In the official EasyBuild repository, find:
- What toolchains are most common?
- What's the difference between foss and intel toolchains?

---

## Exercise 4: Template Variables and Expansion

### Task
Understand how EasyBuild expands template variables.

### Starting Code
```python
sources = ['https://example.com/%(name)s-%(version)s.tar.gz']
configopts = '--prefix=%(installdir)s --with-python=%(version_major_minor)s'
```

### What happens when you build `Python-3.9.6`?

**Answer:**
```
sources = ['https://example.com/Python-3.9.6.tar.gz']
configopts = '--prefix=/opt/software/Python/3.9.6-GCCcore-11.2.0 --with-python=3.9'
installdir = '/opt/software/Python/3.9.6-GCCcore-11.2.0'
```

### Exercise
Create your own easyconfig using:
- `%(name)s` - software name
- `%(version)s` - full version
- `%(version_major_minor)s` - major.minor only
- `%(installdir)s` - installation directory

---

## Exercise 5: Dependency Chains

### Task
Understand how dependencies are resolved.

### Scenario
You need to build:
- **GCC** (compiler)
  - Depends on: mpfr, gmp, isl, zlib
  - Doesn't depend on: anything in GCCcore (it IS the core)

- **OpenSSL** (cryptography)
  - Depends on: nothing (minimal)

- **Python** (interpreter)
  - Depends on: OpenSSL, zlib, libffi, bzip2

- **NumPy** (scientific computing)
  - Depends on: Python, BLAS, LAPACK

### Questions
1. In what order must these be built? Why?
   - Answer: GCC/OpenSSL → Python → NumPy (linear dependency chain)

2. Is there parallelism? Where?
   - Answer: OpenSSL can build in parallel with Python's other dependencies

3. What's a "toolchain"?
   - Answer: Pre-built set (GCC + build tools) that everything else depends on

---

## Exercise 6: Testing Your Easyconfig

### Task
Learn how to test easyconfigs before committing.

### Commands

```bash
# 1. Check syntax and structure
eb your-easyconfig.eb --check

# 2. See what would be built (dry-run)
eb your-easyconfig.eb --dry-run

# 3. Check if dependencies are available
eb your-easyconfig.eb --missing

# 4. Actually build (non-verbose)
eb your-easyconfig.eb

# 5. Build with detailed output
eb your-easyconfig.eb -vv

# 6. Force rebuild even if exists
eb your-easyconfig.eb --force

# 7. After building, test the module:
module load Software/version
which software_binary
software_binary --version
```

### Practice
Test one of the examples:
```bash
cd easy_build/04_EXAMPLES
eb Hello-2.10.eb --dry-run
```

---

## Exercise 7: Fixing Build Failures

### Scenario
You run `eb MyPkg-1.0.eb` and get an error:

```
ERROR: Build of 'MyPkg-1.0.eb' failed (return code 1)
Undefined reference to 'openssl_function'
```

### Troubleshooting Steps
1. **Check if dependency is listed**
   ```python
   dependencies = [('OpenSSL', '1.1.1k')]  # Is it there?
   ```

2. **Check if dependency is loadable**
   ```bash
   module load OpenSSL/1.1.1k-GCCcore-11.2.0
   ```

3. **Check if configure found it**
   ```python
   # Look at configure output for  "checking for OpenSSL"
   configopts = '--with-openssl=%(installdir_openssl)s'
   ```

4. **Add to builddeps if needed at compile time**
   ```python
   builddeps = [('pkg-config', '0.29.2')]
   ```

### Practice Task
Pick one of the example easyconfigs and try to "build" it (with --dry-run first):
- What errors do you see?
- What would be missing?
- How would you fix it?

---

## Exercise 8: Custom Patches

### Task
Apply patches to source code during build.

### Scenario
Suppose `Hello-2.10` has a small bug we need to patch.

### Steps
1. Create a patch file (if the bug existed):
   ```patch
   --- hello-2.10/hello.c.orig
   +++ hello-2.10/hello.c
   @@ -1,5 +1,5 @@
    int main() {
   -    printf("Hello World\n");
   +    printf("Hello from EasyBuild!\n");
        return 0;
    }
   ```

2. Save as `hello_custom_message.patch`

3. Apply in easyconfig:
   ```python
   patches = ['hello_custom_message.patch']
   ```

### Create Your Own
Find a small open-source project and:
1. Create a simple patch
2. Add it to an easyconfig
3. Test that it applies correctly

---

## Exercise 9: Writing Sanity Checks

### Task
Ensure your installations are correct with good sanity checks.

### For `Hello-2.10`, good checks would be:
```python
sanity_check_paths = {
    'files': ['bin/hello'],                 # Binary must exist
    'dirs': ['share/man'],                  # Documentation must exist
}

sanity_check_commands = [
    'hello --version',                      # Can run the binary
    'hello 2>&1 | grep -i "hello"',         # Output is sensible
]
```

### Practice
For each example in `04_EXAMPLES/`, write sanity checks:
- zlib-1.2.11.eb
- OpenSSL-1.1.1k.eb
- numpy-1.21.3.eb

What files must exist? What commands should work?

---

## Exercise 10: Building a Real Package

### Challenge Task
Pick a real open-source package and write a complete easyconfig for it.

### Candidates (in order of difficulty)
1. **Easy**: `curl` - HTTP client (CMake, minimal deps)
2. **Medium**: `Git` - Version control (Autotools, depends on  zlib, OpenSSL)
3. **Hard**: `Boost` - C++ libraries (Complex build, many options)

### Steps
1. Download the source
2. Read the build instructions (README, INSTALL)
3. Determine:
   - Build system (Autotools, CMake, custom)
   - Dependencies (compile-time vs runtime)
   - Key configuration options
   - Files to verify in sanity checks

4. Write the easyconfig
5. Test with `--dry-run`
6. Try to build with `--force`

### Success Criteria
- Build completes without errors
- All sanity checks pass
- Module can be loaded
- Software works from the command line

---

## Solutions Checklist

After completing each exercise:
- [ ] Exercise 1: Explained structure of existing easyconfig
- [ ] Exercise 2: Created wget easyconfig with dependencies
- [ ] Exercise 3: Explained toolchains and versions
- [ ] Exercise 4: Used template variables correctly
- [ ] Exercise 5: Mapped dependency chains
- [ ] Exercise 6: Tested easyconfig with various options
- [ ] Exercise 7: Fixed a build failure
- [ ] Exercise 8: Applied a patch file
- [ ] Exercise 9: Wrote sanity checks
- [ ] Exercise 10: Built a real package

You've successfully completed EasyBuild training!

---

## Next Steps

Once you've mastered the basics:

1. **Explore the official repository**
   - https://github.com/easybuilders/easybuild-easyconfigs
   - Look at real-world easyconfigs for your software

2. **Learn advanced topics**
   - Creating custom easyblocks for unique software
   - Parallel dependencies and build optimization
   - Integration with job schedulers (Slurm, etc.)

3. **Contribute**
   - Fix issues in existing easyconfigs
   - Add new easyconfigs to the official repository
   - Share your expertise with the HPC community

4. **Production usage**
   - Set up EasyBuild in your HPC cluster
   - Create organization-specific package sets
   - Document local modifications and customizations
