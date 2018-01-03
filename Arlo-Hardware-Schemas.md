# Overview
This page exists to capture all of the schemas returned by the devices API for all of the various Arlo cameras and basestations. If you happen to have a device that's not documented here, please add the output of the GetDevices() call for that device. Do obscure any personally identifiable data before contributing the schema.

Here's a little helper script to get your device schemas with all sensitive data obscured already:
```
from Arlo import Arlo

import json
import re

USERNAME = 'user@example.com'
PASSWORD = 'supersecretpassword'

def pp(data):
    print(json.dumps(data, indent=4, sort_keys=True))

try:
    arlo = Arlo(USERNAME, PASSWORD)
    
    devices = arlo.GetDevices()
    for i, device in enumerate(devices):
        for key in ['deviceId', 'parentId', 'uniqueId', 'userId', 'xCloudId']:
            if key in device:
                device[key] = re.sub(r'[0-9A-Za-z]', r'X', device.get(key))

        for key in ['deviceName', 'presignedFullFrameSnapshotUrl', 'presignedLastImageUrl', 'presignedSnapshotUrl']:
            device[key] = ""

        device['owner']['ownerId'] = re.sub(r'[0-9A-Za-z]', r'X', device['owner']['ownerId'])
        device['owner']['firstName'] = ""
        device['owner']['lastName'] = ""
        
        devices[i] = device

    pp(devices)
except Exception as e:
    print(e)
```

# Device Types
## basestation
```
    {
        "dateCreated": 1463982313601, 
        "deviceId": "XXXXXXXXXXXXX", 
        "deviceName": "", 
        "deviceType": "basestation", 
        "displayOrder": 1, 
        "firmwareVersion": "1.9.4.0_15548", 
        "interfaceSchemaVer": "2", 
        "interfaceVersion": "i001", 
        "lastModified": 1515000835069, 
        "mediaObjectCount": 0, 
        "modelId": "VMB3010", 
        "owner": {
            "firstName": "", 
            "lastName": "", 
            "ownerId": "XXX-XXXXXXX"
        }, 
        "presignedFullFrameSnapshotUrl": "", 
        "presignedLastImageUrl": "", 
        "presignedSnapshotUrl": "", 
        "properties": {
            "hwVersion": "VMB3010r2", 
            "modelId": "VMB3010", 
            "olsonTimeZone": "America/Chicago"
        }, 
        "state": "provisioned", 
        "uniqueId": "XXX-XXXXXXX_XXXXXXXXXXXXX", 
        "userId": "XXX-XXXXXXX", 
        "userRole": "OWNER", 
        "xCloudId": "XXXX-XXX-XXXXXXX"
    } 
```

## camera
```
    {
        "dateCreated": 1463975729379, 
        "deviceId": "XXXXXXXXXXXXX", 
        "deviceName": "", 
        "deviceType": "camera", 
        "displayOrder": 1, 
        "firmwareVersion": "1.2.16720", 
        "interfaceSchemaVer": "2", 
        "interfaceVersion": "i000", 
        "lastImageUploaded": "true", 
        "lastModified": 1515000835069, 
        "mediaObjectCount": 1, 
        "modelId": "VMC3030", 
        "owner": {
            "firstName": "", 
            "lastName": "", 
            "ownerId": "XXX-XXXXXXX"
        }, 
        "parentId": "XXXXXXXXXXXXX", 
        "presignedFullFrameSnapshotUrl": "", 
        "presignedLastImageUrl": "", 
        "presignedSnapshotUrl": "", 
        "properties": {
            "hwVersion": "H7", 
            "modelId": "VMC3030", 
            "olsonTimeZone": "America/Chicago"
        }, 
        "state": "provisioned", 
        "uniqueId": "XXX-XXXXXXX_XXXXXXXXXXXXX", 
        "userId": "XXX-XXXXXXX", 
        "userRole": "OWNER", 
        "xCloudId": "XXXX-XXX-XXXXXXX"
    }
```

## arloq

## ...