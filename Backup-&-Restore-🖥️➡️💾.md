1. Incremental Backup

👉 Concept:

An incremental backup only backs up the data that has changed since the last backup (whether full or incremental).

Usually, you take one Full Backup first, and after that, each incremental backup contains only the changes since the previous backup.

Example:

Day 1 → Full Backup (100 GB)

Day 2 → Incremental Backup (only changed data since Day 1, say 10 GB)

Day 3 → Incremental Backup (only changed data since Day 2, say 5 GB)

Day 4 → Incremental Backup (only changed data since Day 3, say 8 GB)

👉 Pros:

Saves storage space.

Backup is fast.

👉 Cons:

Restore is complex → you need Full Backup + All Incrementals.

If one incremental backup is lost/corrupt, the recovery may fail.

Differential Backup

👉 Concept:

A differential backup always backs up all the data that has changed since the last Full Backup.

The size of the backup grows with each day until the next full backup is taken.

👉 Example:

Day 1 → Full Backup (100 GB)

Day 2 → Differential Backup (changes since Day 1, say 10 GB)

Day 3 → Differential Backup (changes since Day 1, now 15 GB)

Day 4 → Differential Backup (changes since Day 1, now 20 GB)

👉 Pros:

Restore is easy → only need Full Backup + Latest Differential Backup.

Recovery is faster compared to Incremental.

👉 Cons:

Takes more storage.

Backup time increases as more changes accumulate.



