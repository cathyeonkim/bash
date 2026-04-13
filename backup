#!/bin/bash

TARGET_DIR=${1:-.}
DAYS=${2:-30}
BACKUP_DIR="$HOME/backup_archive"

if [ ! -d "$BACKUP_DIR" ]; then
    mkdir -p "$BACKUP_DIR"
fi

if [ ! -d "$TARGET_DIR" ]; then
    echo "Error: Target directory '$TARGET_DIR' not found."
    exit 1
fi

TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
BACKUP_FILE="$BACKUP_DIR/backup_${TIMESTAMP}.tar.gz"

FILE_COUNT=$(find "$TARGET_DIR" -maxdepth 1 -type f -mtime +"$DAYS" 2>/dev/null | wc -l)

if [ "$FILE_COUNT" -eq 0 ]; then
    echo "No files older than $DAYS days found in '$TARGET_DIR'."
    exit 0
fi

echo "Backing up $FILE_COUNT files older than $DAYS days from '$TARGET_DIR'..."

find "$TARGET_DIR" -maxdepth 1 -type f -mtime +"$DAYS" -print0 2>/dev/null | tar -czvf "$BACKUP_FILE" --null -T -

if [ $? -eq 0 ]; then
    find "$TARGET_DIR" -maxdepth 1 -type f -mtime +"$DAYS" -print0 2>/dev/null | xargs -0 rm -f
    echo "Success! Backup saved at: $BACKUP_FILE"
else
    echo "Error: Backup process failed."
    rm -f "$BACKUP_FILE"
    exit 1
fi
