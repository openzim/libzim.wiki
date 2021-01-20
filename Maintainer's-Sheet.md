# Description

This page list all assumptions, requirements, features, components, aspects, etc, related to `libzim` that its maintainer must know about. When making or reviewing a non-local enhancement or change to `libzim` you should scan this list and ask yourself whether your change affects any of its items. Of course, this list must be kept up-to-date.

# Requirements

- Cross-platformness (note: a limited subset of functionality may be exempt from this requirement)
    - Supported platforms:  
        - Linux
        - Android
        - iOS
        - MacOS
        - Windows
        - FreeBSD (?)
    - Cross-platformness of the source code
    - Cross-platformness of ZIM archives

- Backward compatibility
    - Read ZIM archives of previous versions

- Thread safety

- Bindings to high level programming languages
    - Python
    - node

# Non-Requirements

There is no commitment to support items in this section

- Handling of ZIM archives created by an official version of libzim that was declared buggy or obsolete

# Public features

- Access by path/url order
- Access by title order
- Access by efficient/internal order
- Support for direct access to (some) items
- Support for multipart ZIM files
- Compression
    - LZMA
    - Zstd
- Search
    - by title (suggestion mode)
    - full text
- ZIM namespaces
    - [old scheme](https://wiki.openzim.org/wiki/ZIM_file_format_old_namespace#Namespaces)
    - [new scheme](https://wiki.openzim.org/wiki/ZIM_file_format#Namespaces)

# Internal/implementation-specific features
- Caching of clusters
- Caching of dirents
- Usage of mmap
- Lazy/incremental decompression of clusters

# ZIM file content & layout
- Table of dirent pointers: required; can be anywhere in the archive; currently created at the end (before the checksum)
- Table of title ordered listing: required; can be anywhere in the archive
- Table of cluster pointers: required; can be anywhere in the archive; currently created at offset 1024)
- MIME list: optional; if present, is at a fixed location, immediately following the ZIM header
- Checksum: optional; if present, is at the very end of the archive

# Unsorted


# Current assumptions
- MIME list size <= 944 (the space between the end of the ZIM header and the beginning of the cluster pointer table)

# Non-assumptions

This section lists things that one might wrongly assume about ZIM archives or libzim

- Dirents in a ZIM archive are *not* necessarily laid out contiguously and/or in the same order as their pointers in the dirent table.