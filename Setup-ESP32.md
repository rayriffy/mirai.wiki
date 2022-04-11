## Prerequisites


- Store ID (can be found in admin dashboard)
- Arcade ID (can be found in admin dashboard)
- Local IP address of Raspberry Pi server

## Part 1: Writing firmware into ESP32

## Part 2: Install into arcade cabinets

### Step 1: Read arcade schematics

Every arcade cabinets always comes with it's own service manual which details all of the schematics of the machine.

You have to identify 2 cables, **signal** cable where signal being sent when coin has been inserted and **ground** cable that uses to complete the circuit with that signal cable.

**Failure to do this could result in permanent damage to arcade cabinet**

### Step 2: Expose copper inside the line

We have to use T-Type cable clamp to safely secure cable that we're going to be hijacked. In order to that, you have to remove a bit of electrical insulation.

Use sharp knife to slowly peel off some of insulation.

**WARNING: Please be gentle, it's possible for you to accidentally cut the wire**

![IMG_0637](https://user-images.githubusercontent.com/22584594/162782467-6cdce580-b2ac-4c0b-bdc3-6e4e901f1e01.jpg)

## Step 3: Apply the clamp

Apply T-Type clamp to the exposed wire.

| Installing | After installed |
| - | - |
| ![IMG_0640](https://user-images.githubusercontent.com/22584594/162782927-d3051ac3-a7d8-4140-9f97-d9270c985a84.jpg) | ![IMG_0644](https://user-images.githubusercontent.com/22584594/162782934-9139b54b-2682-4066-b2a5-82637d0bd791.jpg) |


