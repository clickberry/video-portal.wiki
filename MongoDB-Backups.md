Currently we're using Replica Set with Arbiter for a production deployment which provide redundancy and high availability.

As a regular policy we should create backups based on time schedule.

# Create Backup
Data could be copied from the MongoDB secondary node as follows:
```
mongodump --host {hostname} --port {port} --db clickberry --authenticationDatabase admin --username {user} --password {password} --out {path-to-backups}
```

# Restore Backup
Data restore from backup to MongoDB primary node could be restored as follows:
```
mongorestore --host {hostname} --port {port} --db clickberry --drop --authenticationDatabase admin --username {username} --password {password} {path-to-db-backup}
```