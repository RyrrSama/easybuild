# EasyBuild Best Practices

## 1. Version Management

### Use Semantic Versioning
```python
# Good
name = 'Python'
version = '3.9.6'

# Avoid floating versions
version = '3.9'  # Too vague
```

### Pin Dependency Versions
```python
# Good - explicit versions
dependencies = [
    ('OpenSSL', '1.1.1k'),
    ('zlib', '1.2.11'),
]

# Bad - ambiguous
dependencies = [
    ('OpenSSL', '1.1'),  # Which patch version?
]
```

## 2. Naming Conventions

Follow the EasyBuild standard naming:
- **Easyconfig filename**: `SoftwareName-version[-toolchain][-extra].eb`
- **Package name**: CamelCase (e.g., `Python`, `OpenSSL`, `GCC`)
- **Versions**: Exact version from upstream (e.g., `3.9.6`, not `3.9.6.0`)

Examples:
```
GCC-11.2.0.eb
Python-3.9.6-GCCcore-11.2.0.eb
numpy-1.21.3-GCCcore-11.2.0-Python-3.9.6.eb
```

## 3. Checksums and Security

**Always include checksums** for downloaded sources:

```python
# Get SHA256 using curl and sha256sum
sources = ['https://example.com/pkg-1.0.tar.gz']
checksums = ['abc123def456...']  # SHA256 hash
```

```bash
# Generate checksums
wget https://example.com/pkg-1.0.tar.gz
sha256sum pkg-1.0.tar.gz
```

## 4. Sanity Checks

Make checks comprehensive but not excessive:

```python
# Good - verify critical functionality
sanity_check_paths = {
    'files': ['bin/python', 'lib/libpython3.9.so'],
    'dirs': ['lib/python3.9/site-packages'],
}

sanity_check_commands = [
    'python --version',
    'python -c "import sys; sys.exit(0)"',
]

# Excessive - too many commands
sanity_check_commands = [
    'python test_1.py',
    'python test_2.py',
    'python test_3.py',
    # ... many more
]
```

## 5. Documentation

Add documentation in the easyconfig:

```python
# Describe what this package does
description = 'Python programming language and interpreter'

# Include official homepage
homepage = 'https://www.python.org/'

# Document any special requirements
# Custom compiler flags needed for performance
# configopts = '--enable-optimizations'
```

## 6. Dependency Management

### Separate Build and Runtime Dependencies

```python
builddeps = [
    ('CMake', '3.20.1'),    # Only needed for building
    ('autotools', '20210101'),
]

dependencies = [
    ('OpenSSL', '1.1.1k'),  # Needed at runtime
    ('zlib', '1.2.11'),
]
```

### Use Template Variables for Dependency Paths

```python
# Instead of hardcoding paths:
configopts = '--with-zlib=/opt/software/zlib/1.2.11/GCCcore-11.2.0'

# Use variables:
configopts = '--with-zlib=%%(installdir_zlib)s'
```

## 7. Parallel Building

Enable parallel builds for faster compilation:

```python
parallel = 16  # Use 16 cores

# Or make it dynamic
import multiprocessing
parallel = multiprocessing.cpu_count()
```

But make sure the software supports parallel builds!

## 8. Environment Variables

Set up minimal, necessary environment variables:

```python
# Good - only set what's needed
modextravars = {
    'PYTHONPATH': '%(installdir)s/lib/python%(version_major_minor)s/site-packages',
}

# Insufficient - PATH already in module system
# modextravars = {
#     'PATH': '%(installdir)s/bin',
# }
```

## 9. Testing Your Easyconfig

### Local Testing

```bash
# Build with verbose output
eb My-Software-1.0.eb -vv

# Force rebuild (ignore cache)
eb My-Software-1.0.eb --force

# Dry run (show what would happen)
eb My-Software-1.0.eb --dry-run

# Check if module loads
module load My-Software/1.0
```

### Validation Checks

```bash
# Lint easyconfig for common issues
eb My-Software-1.0.eb --check

# Verify dependencies are available
eb My-Software-1.0.eb --missing
```

## 10. Common Pitfalls to Avoid

### ❌ Don't: Hardcode paths
```python
configopts = '--prefix=/opt/software/my-pkg/1.0'
```

### ✅ Do: Use EasyBuild variables
```python
configopts = '--prefix=%(installdir)s'
```

---

### ❌ Don't: Ignore build failures
```python
# Silent failures are dangerous
ignore_ssl_verify = True
allow_system_libs = True
```

### ✅ Do: Fail fast and verify
```python
sanity_check_commands = [
    'pkg-config --version',
    'pkg-config --modversion mylib',
]
```

---

### ❌ Don't: Assume dependency structure
```python
configopts = '--with-openssl=../openssl'  # Fragile!
```

### ✅ Do: Use template variables
```python
configopts = '--with-openssl=%(installdir_openssl)s'
```

---

### ❌ Don't: Pin to specific toolchain
```python
# This easyconfig only works with one toolchain
toolchain = {'name': 'foss', 'version': '2021b'}
```

### ✅ Do: Make it flexible
```python
# Works with any GCCcore version
toolchain = {'name': 'GCCcore', 'version': '11.2.0'}
```

---

### ❌ Don't: Leave TODO comments
```python
configopts = '--enable-shared'  # TODO: test with static builds
```

### ✅ Do: Resolve issues before committing
```python
# Only enable shared builds (static builds cause issues with -fPIC)
configopts = '--enable-shared'
```

## 11. Performance Tips

### Use Optimization Flags
```python
# For numerical code
buildopts = '-O3 -march=native -DNDEBUG'

# Or via configure
configopts = '--enable-optimizations'
```

### Link-Time Optimization
```python
buildopts = '-flto'
```

### Profile-Guided Optimization (Python)
```python
configopts = '--enable-optimizations --with-lto'
```

## 12. Contributing to Official Repository

If sharing your easyconfig:

1. **Test thoroughly** with `--force`
2. **Add comprehensive documentation**
3. **Use consistent naming** (CamelCase)
4. **Check for similar easyconfigs** to follow patterns
5. **Provide checksums** for all sources
6. **Document non-obvious steps** in easyconfig comments
7. **Make it reproducible** on different systems

## Example: Well-Written Easyconfig

```python
# A good easyconfig follows all best practices
easyblock = 'ConfigOpts'

name = 'FFTW'
version = '3.3.10'
homepage = 'http://www.fftw.org/'
description = 'FFTW is a library for computing the Fast Fourier Transform'

# Clear toolchain specification
toolchain = {'name': 'GCCcore', 'version': '11.2.0'}

# Pinned versions from official sources
sources = ['http://www.fftw.org/fftw-%(version)s.tar.gz']
checksums = ['8aac833c943d8e30d72d149e1055...']

# Clear separation of dependencies
builddeps = []
dependencies = []

# Well-documented configuration
preconfigopts = 'export CFLAGS="-O3 -march=native -fPIC" && '
configopts = '--enable-shared --enable-float --enable-sse --enable-avx --enable-avx2'

# Comprehensive sanity checks
sanity_check_paths = {
    'files': ['lib/libfftw3f.so', 'include/fftw3.h'],
    'dirs': ['include', 'lib'],
}

sanity_check_commands = [
    'fftw-wisdom-to-conf -h',
]

# Module environment setup
modextravars = {
    'FFTW_DIR': '%(installdir)s',
}
```

This easyconfig:
- ✅ Uses clear naming conventions
- ✅ Includes checksums for security
- ✅ Has comprehensive sanity checks
- ✅ Uses template variables
- ✅ Is well-documented
- ✅ Follows best practices
