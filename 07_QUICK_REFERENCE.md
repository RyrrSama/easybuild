# EasyBuild Quick Reference

## Installation

```bash
# Install EasyBuild
pip install --upgrade easybuild

# Or from source
git clone https://github.com/easybuilders/easybuild.git
cd easybuild && pip install -e .

# Verify installation
eb --version
```

## Common Commands

```bash
# Search for existing easyconfigs
eb --search Python
eb -S Python              # Short form

# Build an easyconfig
eb Python-3.9.6.eb

# Build with options
eb Python-3.9.6.eb -v    # Verbose
eb Python-3.9.6.eb -vv   # Very verbose
eb Python-3.9.6.eb --force  # Force rebuild

# Dry-run (show what would happen)
eb Python-3.9.6.eb --dry-run

# Check what would be built
eb Python-3.9.6.eb --check

# Show missing dependencies
eb Python-3.9.6.eb --missing

# List built modules
module avail

# Load a module
module load Python/3.9.6-GCCcore-11.2.0

# See what a module provides
module show Python/3.9.6-GCCcore-11.2.0
```

## Easyconfig File Template

```python
easyblock = 'ConfigOpts'       # Build system type

name = 'SoftwareName'
version = '1.2.3'
homepage = 'https://...'
description = 'What this software does'

toolchain = {'name': 'GCCcore', 'version': '11.2.0'}

sources = ['https://example.com/pkg-%(version)s.tar.gz']
checksums = ['sha256_hash_here']

builddeps = [('CMake', '3.20.1')]    # Build-time dependencies
dependencies = [('zlib', '1.2.11')]   # Runtime dependencies

# Build configuration
configopts = '--enable-shared'
buildopts = ''
installopts = ''

# Verification
sanity_check_paths = {
    'files': ['bin/exe', 'lib/libfoo.so'],
    'dirs': ['include'],
}

sanity_check_commands = [
    'exe --version',
]

# Environment setup
modextravars = {
    'MYVAR': '%(installdir)s/data',
}
```

## Common Easyblocks

| Easyblock | Use Case | Build System |
|-----------|----------|--------------|
| ConfigOpts | Standard Unix software | GNU Autotools |
| CMakeMake | Modern C++ projects | CMake |
| PythonPackage | Python packages | setuptools/pip |
| MakeCp | Simple Makefile projects | Make |
| Waf | WafTools projects | Waf |
| SCons | SCons-based builds | SCons |
| Bazel | Google Bazel | Bazel |

## Template Variables

| Variable | Expands To | Example |
|----------|-----------|---------|
| `%(name)s` | Package name | `Python` |
| `%(version)s` | Full version | `3.9.6` |
| `%(version_major)s` | Major version | `3` |
| `%(version_minor)s` | Minor version | `9` |
| `%(version_micro)s` | Micro version | `6` |
| `%(version_major_minor)s` | Major.minor | `3.9` |
| `%(installdir)s` | Installation path | `/opt/software/Python/3.9.6-...` |
| `%(installdir_DEP)s` | Dep install path | `/opt/software/zlib/1.2.11-...` |
| `%(toolchain_name)s` | Toolchain name | `GCCcore` |
| `%(toolchain_version)s` | Toolchain version | `11.2.0` |

## Configuration Options Examples

### GNU Autotools (ConfigOpts)
```python
configopts = '--enable-shared --enable-static'
configopts += ' --with-openssl=%(installdir_openssl)s'
configopts += ' --prefix=%(installdir)s'
```

### CMake (CMakeMake)
```python
configopts = '-DCMAKE_BUILD_TYPE=Release'
configopts += ' -DBUILD_SHARED_LIBS=ON'
configopts += ' -DCMAKE_INSTALL_PREFIX=%(installdir)s'
```

### Python (PythonPackage)
```python
use_pip = True
install_src_dir = 'src'
```

## Dependency Formats

```python
# Simple dependency
dependencies = [('zlib', '1.2.11')]

# With toolchain version
dependencies = [('zlib', '1.2.11', '-GCCcore-11.2.0')]

# Multiple versions tracked
dependencies = [
    ('Python', '3.9.6'),
    ('zlib', '1.2.11'),
]

# Python version varies by parent version
pyver = '3.9.6' if version >= '2.0' else '3.8.0'
dependencies = [('Python', pyver)]
```

## Sanity Check Examples

```python
# Check files exist
sanity_check_paths = {
    'files': [
        'bin/python',
        'lib/libpython3.9.so',
    ],
}

# Check directories exist
sanity_check_paths = {
    'dirs': [
        'lib/python3.9/site-packages',
        'share/doc',
    ],
}

# Check commands work
sanity_check_commands = [
    'python --version',
    'python -c "import sys; print(sys.version)"',
    '%(name)s-config --version',
]
```

## Environment Variables in Modules

```python
# Add to PATH, LD_LIBRARY_PATH, etc (automatic)
modextravars = {
    'CUSTOM_VAR': 'value',
    'PYTHONPATH': '%(installdir)s/lib/python3.9/site-packages',
}

# Create aliases (automatic prepend/append)
modsharedvars = {
    'PATH': '%(installdir)s/bin',
}

# Module conflicts
conflict = ('Python', '3.8.0')  # Can't load with Python 3.8

# Module provides
provides = ['python']  # This module provides 'python'
```

## Build Stages (Hooks)

```python
# Pre/post hooks available:
def pre_configure_step(self):
    self.log.info("Before./configure")

def pre_build_step(self):
    self.log.info("Before make")

def pre_install_step(self):
    self.log.info("Before make install")

def post_install_step(self):
    self.log.info("After make install")
```

## Troubleshooting Commands

```bash
# See detailed build log
tail -f /home/user/.local/easybuild/logs/...log

# List all modules for debugging
module list

# Show module dependencies
module show Python/3.9.6-GCCcore-11.2.0

# Unload a module
module unload Python/3.9.6-GCCcore-11.2.0

# Purge all modules
module purge

# Check if tool is available
which python

# Verify binary works
/opt/software/Python/3.9.6-GCCcore-11.2.0/bin/python --version
```

## Common Build Failures & Fixes

| Error | Likely Cause | Fix |
|-------|--------------|-----|
| `command not found` | Missing tool | Add to builddeps |
| `#include <file.h> not found` | Missing header | Add dependency, set CPATH |
| `undefined reference to foo` | Missing library | Add dependency, use `-L` flag |
| `permission denied` | Can't write to install dir | Check install location permissions |
| `module not found` | Module not generated | Check sanity checks, look at logs |

## Performance Tips

```python
# Enable optimizations
configopts = '--enable-optimizations'

# Link-time optimization
buildopts = '-flto -O3'

# Parallel build
parallel = 16

# Profile-guided optimization
configopts = '--enable-pgo'
```

## Getting Help

- Official docs: https://easybuild.readthedocs.io/
- GitHub: https://github.com/easybuilders/easybuild
- Easyconfigs repo: https://github.com/easybuilders/easybuild-easyconfigs
- Search existing configs: `eb --search keyword`
- Gitter chat: Gitter for EasyBuild community
