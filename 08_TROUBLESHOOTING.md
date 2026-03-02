# EasyBuild Troubleshooting Guide

## Common Issues and Solutions

### Build Tools & Dependencies

#### Issue: "command not found: gcc" or "no C compiler"

**Symptoms:**
```
ERROR: command not found: gcc
```

**Causes:**
- System doesn't have a C compiler installed
- GCC is not in PATH
- You need to load a GCC module first

**Solutions:**

Option 1: Check if GCC is available
```bash
which gcc
gcc --version
```

Option 2: Load GCC module (if in HPC environment)
```bash
module load GCC/11.2.0
```

Option 3: Your easyconfig declares the wrong toolchain
```python
# If you need GCC, use this:
toolchain = {'name': 'GCCcore', 'version': '11.2.0'}

# Or for intel compiler:
toolchain = {'name': 'intel', 'version': '2021b'}
```

---

#### Issue: "cannot find -lsomething" or "library not found"

**Symptoms:**
```
/usr/bin/ld: cannot find -lopenssl
```

**Root Cause:**
The linker can't find a library that the software needs.

**Solutions:**

1. Check if the dependency is listed:
```python
dependencies = [('OpenSSL', '1.1.1k')]  # Is OpenSSL here?
```

2. Verify the dependency is built:
```bash
module avail OpenSSL
module load OpenSSL/1.1.1k-GCCcore-11.2.0  # Can you load it?
```

3. Use template variables to tell configure where to find it:
```python
configopts = '--with-openssl=%(installdir_openssl)s'
```

4. Add pkg-config as build dependency:
```python
builddeps = [('pkg-config', '0.29.2')]

# Then in configopts:
configopts = 'pkg-config --cflags --libs openssl'
```

---

#### Issue: "checked failed for package X"

**Symptoms:**
```
ERROR: sanity check failed
```

**Cause:**
The software built, but sanity checks failed. Something is wrong with the installation.

**Debug:**

1. Check what the error message says (look for "ERROR" in logs)
2. Verify the files/dirs mentioned actually exist:
```bash
ls -la /opt/software/MySoftware/1.0/bin/myexe
ls -la /opt/software/MySoftware/1.0/lib/libfoo.so
```

3. If files don't exist:
   - Something failed during installation
   - Check build logs: `cat /home/<user>/.local/easybuild/logs/...log`
   - Look for actual build errors (not just sanity check failures)

4. If files exist but sanity check fails:
   - Check if the sanity check paths are correct:
   ```python
   sanity_check_paths = {
       'files': ['bin/myexe'],  # Correct? Not 'bin/wrong_name'?
       'dirs': ['lib'],
   }
   ```
   - The paths are relative to `%(installdir)s`

---

### Configuration & Build Issues

#### Issue: "configure: command not found"

**Symptoms:**
```
./configure: command not found
```

**Causes:**
- Using wrong easyblock (should use ConfigOpts)
- Source wasn't extracted
- Actually a CMake project, should use CMakeMake

**Solutions:**

1. Check the easyblock:
```python
# For autotools projects:
easyblock = 'ConfigOpts'

# For CMake projects:
easyblock = 'CMakeMake'

# For plain Makefile:
easyblock = 'MakeCp'
```

2. Verify sources are being downloaded and extracted:
```python
sources = ['https://example.com/pkg-%(version)s.tar.gz']

# If auto-extraction doesn't work:
extract_sources = False
# Then manually unpack in a hook
```

---

#### Issue: "Make: *** [Makefile] Error 1"

**Symptoms:**
```
make[3]: *** [Makefile:123: all] Error 1
make[2]: *** [Makefile:45: something] Error 1
```

**Diagnosis:**
The actual error is usually above this line. Look for:
- Compilation errors (gcc errors)
- Missing headers (#include errors)
- Missing functions (undefined reference)

**Common Causes:**

1. **Missing header file:**
```
error: foo.h: No such file or directory
```
→ Add the package providing foo.h to dependencies

2. **Undefined reference:**
```
undefined reference to `sqrt'
```
→ Need to link with math library: `configopts = '--with-math-lib=m'`

3. **Compiler not found:**
```
gcc: command not found
```
→ Toolchain or build dependencies are wrong

---

#### Issue: "Permission denied" during installation

**Symptoms:**
```
ERROR: Couldn't write to install directory
ERROR: Permission denied
```

**Causes:**
- Installation directory doesn't exist and can't create it
- Incorrect ownership or permissions
- Running as wrong user

**Solutions:**

1. Check where EasyBuild wants to install:
```bash
eb MyPkg-1.0.eb --show-config | grep installpath
```

2. Ensure the directory is writable:
```bash
ls -ld /opt/software
```

3. If permission denied, fix ownership:
```bash
sudo chown -R $USER:$USER /opt/software
sudo chmod -R u+w /opt/software
```

4. Or use a different install location in your easyconfig:
```python
# In EasyBuild configuration file or custom easyconfig
installdir = '/home/username/local/easybuild/software/...'
```

---

### Dependency Issues

#### Issue: "Module version not found" or "module not found"

**Symptoms:**
```
ERROR: Required module 'OpenSSL/1.1.1k-GCCcore-11.2.0' not found
```

**Causes:**
- Dependency isn't built yet
- Different version is built
- Module paths not set correctly

**Solutions:**

1. Check what's available:
```bash
module avail OpenSSL
```

2. Build the missing dependency:
```bash
eb OpenSSL-1.1.1k.eb
```

3. Try different version if exact version unavailable:
```python
# If OpenSSL/1.1.1k unavailable, try:
dependencies = [('OpenSSL', '1.1.1j')]  # Try different patch version
```

4. Check module path is set:
```bash
echo $MODULEPATH
module load use.own
module avail
```

---

#### Issue: "Circular dependency" or dependency conflicts

**Symptoms:**
```
ERROR: Circular dependency detected: A->B->A
ERROR: conflicting dependencies
```

**Example Problem:**
```
MyApp depends on: Python-3.9.6
Python depends on: zlib
zlib depends on: MyApp  ← CIRCULAR!
```

**Solution:**
Reorganize dependencies so there are no loops. Dependencies must form a directed acyclic graph (DAG):

```
gcc (base)
  ↓
zlib (depends on gcc)
  ↓
openssl (depends on zlib, gcc)
  ↓
python (depends on openssl, zlib, gcc)
  ↓
myapp (depends on python, includes it implicitly)
```

---

### Module Loading Issues

#### Issue: "module load" fails or module not in PATH

**Symptoms:**
```bash
$ module load Python/3.9.6
Module not found
```

**Causes:**
- Module wasn't generated after build
- Module path $MODULEPATH doesn't include the directory
- Module name is wrong (check exact case/version)

**Solutions:**

1. Find where modules actually are:
```bash
find /opt -name "*.lua" -o -name "*modulefiles*" | head -20
```

2. Add to module path:
```bash
module use /opt/software/modulefiles
```

3. Check module name exactly:
```bash
module avail | grep -i python
# Might show: Python/3.9.6-GCCcore-11.2.0
# Not just: Python/3.9.6
```

4. Load with full version string:
```bash
module load Python/3.9.6-GCCcore-11.2.0
```

---

#### Issue: "Library not found at runtime"

**Symptoms:**
```
 error while loading shared libraries: libfoo.so: cannot open shared object file
```

**When Running:**
```bash
$ python --version
python: error while loading shared libraries: libpython3.9.so.1.0: cannot open shared object file: No such file or directory
```

**Causes:**
- LD_LIBRARY_PATH isn't set
- You forgot to load the module
- Library path changed between systems

**Solutions:**

1. Always load the module first:
```bash
module load Python/3.9.6-GCCcore-11.2.0
python --version  # Now works
```

2. Check what module sets:
```bash
module show Python/3.9.6-GCCcore-11.2.0 | grep LD_LIBRARY_PATH
```

3. Manually set if needed (in easyconfig):
```python
modextravars = {
    'LD_LIBRARY_PATH': '%(installdir)s/lib:$LD_LIBRARY_PATH',
}
```

---

### Version and Naming Issues

#### Issue: Double-checking exact dependencies

**Symptom:**
```
ERROR: required module version X found version Y
```

**Solution:**
Create a simplified dependency check:

```bash
# 1. What version of Python is installed?
module avail Python

# 2. What does MyApp need?
grep "dependencies" MyApp-1.0.eb

# 3. Do versions match?
# If not, rebuild MyApp with actual available versions
```

---

### Debugging Commands

When you're stuck, use these to gather information:

```bash
# 1. See full build log
tail -100f /home/$USER/.local/easybuild/logs/MyApp-1.0.log

# 2. Check installed software location
find /opt/software -name "myapp" -type f 2>/dev/null

# 3. Verify library is loadable
ldd /opt/software/MyApp/1.0/bin/myapp

# 4. Check if library path is set
echo $LD_LIBRARY_PATH

# 5. Manually test module
module show MyApp/1.0
module load MyApp/1.0
which myapp
myapp --version

# 6. See what gcc can find
gcc -Lpath -l library -l

print_search_directories
```

---

### Getting Help

If you're still stuck:

1. **Check the build log first** - Most errors are in there
```bash
eb MyPkg-1.0.eb -vv 2>&1 | tee build.log
grep -i error build.log
```

2. **Test manually** - Build the same software without EasyBuild to understand the process:
```bash
cd /tmp
tar xzf mysoftware-1.0.tar.gz
cd mysoftware-1.0
./configure --enable-shared
make
make install
```

3. **Compare with existing easyconfigs** - Look at similar software:
```bash
eb --search "similar software"
# Find and inspect the easyconfig
```

4. **Ask the community**:
   - GitHub issues: https://github.com/easybuilders/easybuild
   - Search existing issues: someone likely had same problem
   - Gitter chat: https://gitter.im/hpcugent/easybuild

---

### Preventive Measures

To avoid issues:

1. **Always include sanity checks**
```python
sanity_check_commands = [
    'myexe --version',
    'mylib-config --version',
]
```

2. **Use checksums** (catch corrupted downloads)
```python
sources = ['https://example.com/pkg.tar.gz']
checksums = ['abc123...']  # SHA256
```

3. **Test locally first**
```bash
eb MyPkg-1.0.eb --dry-run    # See what would happen
eb MyPkg-1.0.eb --check      # Syntax check
eb MyPkg-1.0.eb --missing    # What's missing?
```

4. **Document custom changes**
```python
# If deviating from standard practices, explain why
# Needed custom configure flags due to bug in version 1.0
configopts = '--with-workaround-for-bug'
```

5. **Version pin everything**
```python
# Good - explicit versions
dependencies = [('Python', '3.9.6')]

# Bad - implicit/vague versions
# dependencies = [('Python', '3.9')]
```
