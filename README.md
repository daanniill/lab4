# Hey! I'm Filing Here

In this lab, I successfully implemented a 1 Mib ext2 filesystem img. In the image, we have a root directory called lost+found, a regular file named hello-world and a symbolic link called hello that points to the hello-world file.

## Building

```sh
make
```

## Running

To generate the img:
```sh
./ext2-create
```

Then we can inspect it with
```sh
dumpe2fs cs111-base.img
fsck.ext2 -f -n cs111-base.img
```

We can also inspect its files by mounting it and then unmounting it once done
```sh
mkdir mnt
sudo mount -o loop cs111-base.img mnt
ls -lain mnt
cat mnt/hello-world
readlink mnt/hello
sudo umount mnt
rmdir mnt
```

## Cleaning up

To remove executable, object file, and generated image, run:
```sh
make clean
```
