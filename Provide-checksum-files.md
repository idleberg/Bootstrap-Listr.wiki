As of [`v2.3.0-alpha`](https://github.com/idleberg/Bootstrap-Listr/releases/tag/2.3.0-alpha), file checksums can be displayed below the file name. Enable `process_checksum` in the [general settings](https://github.com/idleberg/Bootstrap-Listr/wiki/Understanding-config.json#general). Supported checksum types are listed under [`checksum_files`](https://github.com/idleberg/Bootstrap-Listr/blob/2.3-dev/src/config.json#L163).

**Example:**

```bash
# Create files
$ echo "Not an ISO image" > somefile.iso

# Create checksums
$ shasum somefile.iso > somefile.iso.sha1sum

# List files
$ ls -1
somefile.iso
somefile.iso.sha1sum
```

With both files uploaded to your public folder, the dear listing should now show the checksum below the file name.

