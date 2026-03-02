# Writing Your First Easyconfig

## Basic Structure

An easyconfig file is a Python script with variables that describe how to build software. Here's a minimal example:

```python
easyblock = 'ConfigOpts'  # Build system type

name = 'Hello'
version = '2.10'
homepage = 'https://www.gnu.org/software/hello/'
description = 'Hello, a simple greeting program'

toolchain = {'name': 'GCCcore', 'version': '11.2.0'}

sources = ['https://ftp.gnu.org/gnu/hello/hello-%(version)s.tar.gz']
checksums = ['abc123...']  # SHA256 hash for security

# Build dependencies - needed during compilation
builddeps = []

# Runtime dependencies
dependencies = []
```

## Your First Build: A Simple C Program

Let's create an easyconfig for a minimal "Hello World" package:

```python
easyblock = 'ConfigOpts'

name = 'HelloWorld'
version = '1.0'
homepage = 'http://example.com/'
description = 'A simple hello world program'

toolchain = {'name': 'GCCcore', 'version': '11.2.0'}

sources = [{
    'download_filename': 'hello-world-1.0.tar.gz',
    'filename': '%(name)s-%(version)s.tar.gz',
}]

# Standard GNU Autotools build system
configopts = ''  # No special configure options needed
```

## Common Easyblock Types

### 1. **ConfigOpts** - GNU Autotools
For software using `./configure && make && make install`
```python
easyblock = 'ConfigOpts'
configopts = '--prefix=${INSTALLDIR} --enable-shared'
```

### 2. **CMakeMake** - CMake
For software using CMake build system
```python
easyblock = 'CMakeMake'
configopts = '-DCMAKE_BUILD_TYPE=Release'
```

### 3. **PythonPackage** - Python packages
For setuptools/pip-based packages
```python
easyblock = 'PythonPackage'
# Automatically runs: python setup.py install
```

### 4. **MakeCp** - Simple Makefile
For software with just a Makefile
```python
easyblock = 'MakeCp'
files_to_copy = [(['bin/*'], 'bin')]
```

## Key Variables Explained

| Variable | Purpose | Example |
|----------|---------|---------|
| `name` | Software name | `'Python'` |
| `version` | Software version | `'3.9.6'` |
| `easyblock` | Build system type | `'ConfigOpts'` |
| `toolchain` | Compiler/tools | `{'name': 'GCCcore', 'version': '11.2.0'}` |
| `sources` | Where to download | List of URLs |
| `checksums` | Security hashes | List of SHA256 values |
| `dependencies` | Runtime dependencies | List of software names |
| `builddeps` | Compilation dependencies | List of software names |
| `configopts` | Configure options | String with flags |
| `sanity_check_paths` | Verify installation | Paths that must exist |

## Variables & Templating

EasyBuild uses template variables that are expanded:

```python
sources = ['https://example.com/%(name)s-%(version)s.tar.gz']
# Expands to: https://example.com/Hello-2.10.tar.gz

buildopts = 'PREFIX=%(installdir)s'
# Expands to: PREFIX=/opt/software/Hello/2.10-GCCcore-11.2.0
```

## Sanity Checks

Verify the installation was successful:

```python
sanity_check_paths = {
    'files': ['bin/python'],           # Files that must exist
    'dirs': ['lib/python3.9/site-packages'],  # Dirs that must exist
}

sanity_check_commands = [
    'python --version',                # Commands to run
]
```

## Complete Example: Building Python

```python
easyblock = 'ConfigOpts'

name = 'Python'
version = '3.9.6'
homepage = 'https://www.python.org/'
description = 'Python programming language'

toolchain = {'name': 'GCCcore', 'version': '11.2.0'}

sources = ['https://www.python.org/ftp/python/%(version)s/Python-%(version)s.tar.xz']
checksums = ['abc123...']

dependencies = [
    ('OpenSSL', '1.1.1k'),
    ('libffi', '3.3'),
    ('bzip2', '1.0.8'),
    ('zlib', '1.2.11'),
]

configopts = '--enable-optimizations --with-lto'

sanity_check_paths = {
    'files': ['bin/python'],
    'dirs': ['lib/python%(version_major_minor)s'],
}

sanity_check_commands = [
    'python --version',
    'python -c "import ssl; print(ssl.OPENSSL_VERSION)"',
]
```

## Tips for Writing Easyconfigs

1. **Start simple**: Begin with ConfigOpts or CMakeMake
2. **Use templates**: Leverage `%(name)s`, `%(version)s`, etc.
3. **Check dependencies**: Mark what's needed at compile time vs runtime
4. **Add sanity checks**: Verify the build actually succeeded
5. **Document versions**: Pin exact versions of dependencies
6. **Test locally**: Build with `eb --force` before contributing
7. **Check existing configs**: Look at similar software in the repo

## Common Problems

**Problem**: Build fails with "command not found"
- **Solution**: Add missing dependency to `dependencies` or `builddeps`

**Problem**: "Permission denied" error
- **Solution**: EasyBuild needs write access to the installation directory

**Problem**: Module not loadable after build
- **Solution**: Check `installdir` setting matches your module search path

## Next Steps

Move on to `03_EASYCONFIG_ADVANCED.md` to learn about:
- Patches and error handling
- Custom build procedures
- Version variables
- Advanced dependency management
