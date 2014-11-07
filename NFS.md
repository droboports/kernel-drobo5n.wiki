## Menuconfig

```
File systems  --->
  Network File Systems  --->
    <*> NFS file system support
    [*]   Provide NFSv3 client support
    [ ]     Provide client support for the NFSv3 ACL protocol extension
    [ ]   Provide NFSv4 client support (EXPERIMENTAL)
    <M> NFS server support
    [*]   Provide NFSv3 server support
    [ ]     Provide server support for the NFSv3 ACL protocol extension
    [ ]     Provide NFSv4 server support (EXPERIMENTAL)
```

## Files

* fs/nfsd/nfsd.ko
