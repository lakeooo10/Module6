
# Module 6 – GNU Coreutils 9.7

## Problem Statement

The goal of this assignment was to modify two GNU Coreutils programs, `ls.c` and `whoami.c`, to change their default output. The `ls` command originally displayed files using its standard format, and the `whoami` command displayed only the current username. I needed to modify both programs to produce the output required by the assignment.

## Describe the Solution

I modified the `ls.c` source file so that running `ls` without additional options displays files in long format, similar to running `ls -l`.

I also modified `whoami.c` so that the program displays the current username with the message `You are:` before it.

After making the changes, I rebuilt GNU Coreutils 9.7 on my Mac and tested both programs in the terminal to confirm that the modified output worked.

## Pros and Cons of My Solution

**Pros**
- The `ls` command displays more information about files by default, including permissions, ownership, size, and modification date.
- The `whoami` command provides a clearer and more descriptive message.
- Both changes were tested after rebuilding the programs.

**Cons**
- The default `ls` output takes up more space on the terminal.
- Users who prefer the original shorter output may find the change less convenient.
- The modified `whoami` output is different from the standard GNU Coreutils output.

## Screenshots
<img width="836" height="110" alt="Screenshot 2026-12-15 at 10 55 46 PM" src="https://github.com/user-attachments/assets/2a26db45-219b-4de8-aab7-855ed54b1029" />
<img width="1186" height="730" alt="Sc 1" src="https://github.com/user-attachments/assets/d23f943e-c071-4038-8dc0-8c12b0366cfb" />
# Module 6 – GNU Coreutils 9.7

## Problem Statement

The goal of this assignment was to modify two GNU Coreutils programs, `ls.c` and `whoami.c`, to change their default output. The `ls` command originally displayed files using its standard format, and the `whoami` command displayed only the current username. I needed to modify both programs to produce the output required by the assignment.

## Describe the Solution

I modified the `ls.c` source file so that running `ls` without additional options displays files in long format, similar to running `ls -l`.

I also modified `whoami.c` so that the program displays the current username with the message `You are:` before it.

After making the changes, I rebuilt GNU Coreutils 9.7 on my Mac and tested both programs in the terminal to confirm that the modified output worked.

## Pros and Cons of My Solution

**Pros**
- The `ls` command displays more information about files by default, including permissions, ownership, size, and modification date.
- The `whoami` command provides a clearer and more descriptive message.
- Both changes were tested after rebuilding the programs.

**Cons**
- The default `ls` output takes up more space on the terminal.
- Users who prefer the original shorter output may find the change less convenient.
- The modified `whoami` output is different from the standard GNU Coreutils output.

## Screenshots

### Modified ls Output

![Modified ls output](screenshots/ls_modified.png)

### Modified whoami Output

![Modified whoami output](screenshots/whoami_modified.png)

### Modified ls Output

![Modified ls output](screenshots/ls_modified.png)

### Modified whoami Output

![Modified whoami output](screenshots/whoami_modified.png)
