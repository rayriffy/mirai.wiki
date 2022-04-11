## Prerequisites

- Arcade ID
- Local IP address of Raspberry Pi server
- Wi-Fi network credentials that able to communicate with Raspberry Pi server

## Part 1: Writing firmware into ESP32

Connect ESP32 to a computer. Then, load file from [esp.ino](https://github.com/rayriffy/mirai/blob/master/esp/esp.ino). After that, change the value of all necessary variables (`WIFI_SSID`, `WIFI_PASSWORD`, `ARCADE_ID`, `SERVER_ADDRESS`). Finally, choose build target to ESP32 then compile and upload software into the module.

## Part 2: Install into arcade cabinets

### Step 1: Read arcade schematics

Every arcade cabinet comes with its service manual which details all of the schematics of the machine.

You have to identify two cables: the **signal** cable, where signals will be sent when a coin has been inserted, and the **ground** cable that completes the circuit with said signal cable.

**Failure to do this could result in permanent damage to the arcade cabinet. Use utmost caution.**

### Step 2: Expose the copper wiring inside the line

We will be using T-Type cable clamps to safely secure the cables that we're going to hijack. In order to do that, you will have to remove a bit of electrical insulation.

Use a sharp knife to slowly peel off some of the insulation.

**WARNING: Please be gentle, it's possible for you to accidentally cut the wire**

![IMG_0637](https://user-images.githubusercontent.com/22584594/162782467-6cdce580-b2ac-4c0b-bdc3-6e4e901f1e01.jpg)

## Step 3: Apply the clamp

Apply a T-Type clamp to the exposed wire.

| Installing | After installation |
| - | - |
| ![IMG_0640](https://user-images.githubusercontent.com/22584594/162782927-d3051ac3-a7d8-4140-9f97-d9270c985a84.jpg) | ![IMG_0644](https://user-images.githubusercontent.com/22584594/162782934-9139b54b-2682-4066-b2a5-82637d0bd791.jpg) |

## Step 4: Prepare cable for insertion

These cables will be connected between the clamp and a 5V relay. You have to prepare it first; one end will be a flat connector to be inserted into the clamp, and the other end will be a regular rounded connector to plug into the relay.

<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/22584594/162784424-578d910f-9f82-4db5-83ee-d8c1959e39c3.jpg" alt="IMG_0625" />
</td>
<td>
<img src="https://user-images.githubusercontent.com/22584594/162784570-ccc969f2-ad36-4a6e-bd34-9a3828eafa75.jpg" alt="IMG_0630" />
</td>
<td>
<img src="https://user-images.githubusercontent.com/22584594/162784662-270b7a63-5412-4398-9365-fc89c69b7924.jpg" alt="IMG_0631" />
</td>
</tr>
</table>

## Step 5: Connect everything together

Complete the circuit


| At T-type clamp | At 5V relay |
| - | - |
| ![IMG_0646](https://user-images.githubusercontent.com/22584594/162786721-25f41fe1-4b24-4878-a41f-6461166bdff5.jpg) | ![IMG_0663](https://user-images.githubusercontent.com/22584594/162786732-41198093-9bac-4da7-a5fa-72cde7348caf.jpg) |

## Step 6: Power the device

Connect to any 5V power source and it should be ready to go!

![IMG_0662](https://user-images.githubusercontent.com/22584594/162787789-ae15a9e7-e12a-40f7-8b70-6abbd9769549.jpg)
