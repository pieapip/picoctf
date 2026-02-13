##


ctf-player@pico-chall$ ls
checksum.txt  decrypt.sh  files

ctf-player@pico-chall$ cat checksum.txt
55b983afdd9d10718f1db3983459efc5cc3f5a66841e2651041e25dec3efd46a

ctf-player@pico-chall$ sha256sum files/* | grep 55b983afdd9d10718f1db3983459efc5cc3f5a66841e2651041e25dec3efd46a
55b983afdd9d10718f1db3983459efc5cc3f5a66841e2651041e25dec3efd46a  files/2cdcb2de

ctf-player@pico-chall$ ./decrypt.sh files/2cdcb2de
****************************

