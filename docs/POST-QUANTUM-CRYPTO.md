# Post-Quantum Cryptography Configuration Guide

English | [中文](POST-QUANTUM-CRYPTO.zh.md)

This build uses the latest official OpenSSL release (OpenSSL 4.x), which includes built-in support for NIST-standardized post-quantum cryptography algorithms.

## Supported algorithms

### Key exchange (KEM)
- **ML-KEM-768** (FIPS 203) - recommended for TLS
- **ML-KEM-1024** (FIPS 203) - higher security level

### Hybrid modes (recommended)
These combine a traditional algorithm with a post-quantum algorithm, for dual protection:
- `X25519MLKEM768` - X25519 + ML-KEM-768
- `SecP256r1MLKEM768` - P-256 + ML-KEM-768
- `SecP384r1MLKEM1024` - P-384 + ML-KEM-1024

### Digital signatures
- **ML-DSA** (FIPS 204) - post-quantum digital signature
- **SLH-DSA** (FIPS 205) - hash-based signature

## Quick configuration

### Basic configuration

```nginx
server {
    listen 443 ssl http2;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    # Enable TLS 1.3
    ssl_protocols TLSv1.3;
    
    # Post-quantum key exchange (hybrid mode)
    ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1;
    
    # TLS 1.3 cipher suites
    ssl_ciphers TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256;
}
```

### Full example

See [examples/nginx-pqc.conf](../examples/nginx-pqc.conf).

## Testing and verification

### 1. Run the test script

```bash
bash examples/test-pqc.sh
```

### 2. Manual test

```bash
# Start the test server
/usr/local/nginx/sbin/nginx -c /tmp/nginx-pqc-test/nginx.conf

# Test the connection
curl -k https://localhost:8443

# See which cipher and curve were used
curl -k -v https://localhost:8443 2>&1 | grep -i 'cipher\|curve'
```

**Expected output**:
```
X-SSL-Cipher: TLS_AES_256_GCM_SHA384
X-SSL-Curve: X25519MLKEM768
```

If it shows `X-SSL-Curve: X25519`, the client does not support post-quantum cryptography and fell back to a traditional algorithm. This is normal behavior.

### 3. Verify post-quantum support

```bash
# Check whether nginx contains ML-KEM code
strings /usr/local/nginx/sbin/nginx | grep -i mlkem

# You should see:
# X25519MLKEM768
# ML-KEM-512
# ML-KEM-768
# ML-KEM-1024
```

## Client compatibility

### Clients that support post-quantum cryptography
- **Chrome 116+** (August 2023) - full support
- **Firefox 119+** (October 2023) - full support
- **Edge 116+** (August 2023) - full support
- **Safari 17.4+** (March 2024) - partial support
- **OpenSSL 3.5+** (April 2025) - full support
- **curl 8.5+** (requires OpenSSL 3.5+) - full support

### Test whether a client supports it

Visit a site configured for post-quantum cryptography and check the response headers:
```bash
curl -k -v https://your-domain.com 2>&1 | grep "X-SSL-Curve"
```

- Shows `X25519MLKEM768` → the client supports post-quantum cryptography
- Shows `X25519` → the client does not support it, and the connection fell back to a traditional algorithm

### Clients that do not support it
The fallback in the configuration automatically uses a traditional algorithm (X25519, P-256):

```nginx
ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1;
#              ^^^^^^^^^^^^^^ preferred  ^^^^^^ fallback
```

**Important**: Even if the client does not support post-quantum cryptography, the connection is still secure (it uses traditional TLS 1.3).

## Performance impact

- **Handshake time**: increases by 5-15ms (post-quantum key exchange)
- **CPU usage**: increases by 10-20% (during the handshake)
- **Bandwidth**: increases by 1-2KB (key-exchange data)
- **Performance after the connection is established**: no impact

## Security recommendations

1. **Use hybrid mode**: `X25519MLKEM768` provides dual protection
2. **Keep TLS 1.3**: post-quantum algorithms require TLS 1.3
3. **Update regularly**: follow NIST standard updates
4. **Monitor compatibility**: check which clients support it

## Troubleshooting

### Issue: shows X25519 instead of X25519MLKEM768

**Cause**: the client does not support post-quantum algorithms

**Verify**:
```bash
# Check whether nginx supports it
strings /usr/local/nginx/sbin/nginx | grep X25519MLKEM768

# Check the client version
curl --version  # requires curl 8.5+ and OpenSSL 3.5+
```

**Solution**:
- This is normal fallback behavior, not an error
- Test with a modern browser (Chrome 116+, Firefox 119+)
- Or upgrade curl and OpenSSL

### Issue: client connection fails

**Cause**: configuration error or missing fallback algorithm

**Solution**: make sure a fallback algorithm is configured
```nginx
ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1;
```

### Issue: nginx fails to start

**Cause**: OpenSSL version is too old

**Solution**: confirm that OpenSSL 4.0+ is used
```bash
/usr/local/nginx/sbin/nginx -V 2>&1 | grep OpenSSL
# Should show: built with OpenSSL 4.0.0
```

### Issue: cannot tell whether post-quantum was used

**Solution**: add response headers that show the cryptographic details
```nginx
add_header X-SSL-Cipher $ssl_cipher always;
add_header X-SSL-Curve $ssl_curve always;
```

Then visit the site and check the response headers.

## References

- [NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [OpenSSL 3.5 Release Notes](https://www.openssl.org/news/openssl-3.5-notes.html)
- [Open Quantum Safe Project](https://openquantumsafe.org/)
- [ML-KEM (FIPS 203)](https://csrc.nist.gov/pubs/fips/203/final)
- [ML-DSA (FIPS 204)](https://csrc.nist.gov/pubs/fips/204/final)
