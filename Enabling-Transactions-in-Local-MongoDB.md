This guide shows how to enable transactions on a local MongoDB instance.

---

## 1. Locate MongoDB Configuration File

- **Windows default:**  
  `C:\Program Files\MongoDB\Server\<version>\bin\mongod.cfg`  
- **Linux default:**  
  `/etc/mongod.conf`

---

## 2. Edit Config File to Enable Replica Set

Open the config file and add or modify the `replication` section:

```yaml
storage:
  dbPath: C:\data\db      # Path to your MongoDB data
  journal:
    enabled: true

systemLog:
  destination: file
  path: C:\data\log\mongod.log
  logAppend: true

net:
  bindIp: 127.0.0.1
  port: 27017

replication:
  replSetName: "rs0"      # Enable replica set by adding this line
```


## 3. Restart MongoDB 
 Restart mongoDB from services.

## 4. Initialize the Replica Set

1. **Open the Mongo shell:**

```bash
mongo

Run the following command to initialize the replica set:

rs.initiate()

Expected output if successful:  { "ok" : 1 }