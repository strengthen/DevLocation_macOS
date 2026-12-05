# DevLocation

**English** | [中文](README_CN.md)

DevLocation simulates GPS on an iPhone or iPad with Developer Mode enabled, so you can test apps that depend on location. The **signed macOS app** sends the simulated location. The **iOS app** shows status, sends remote commands, and unlocks membership. Use both together.

| | iOS app | Signed macOS app |
| --- | --- | --- |
| Get it | [App Store](https://apps.apple.com/app/id6806795118) | [DevLocation.zip](DevLocation.zip) in this repository |
| Requires | iOS 18 or later | macOS 14 or later |
| What it does | View the simulation, pick a place, play saved items, record a real track, and buy membership | Connect the device and simulate a point, a route, or a test scenario |

The signed Mac app works over a cable or the same Wi-Fi network. Buy membership on iOS; a connected signed Mac unlocks with it. Without membership, one free simulation is available each day.

## iOS app

The iOS app on the App Store is the companion. It shows the location the Mac is simulating, and it can send actions back to the Mac: tap the map, search for an address, play a saved place or route, or hand a real walk to the Mac for playback. Pause, resume, and stop are available on the phone.

In **Me**, you can buy membership, download the signed Mac app, and read the connection steps.

### How to use

1. Install [DevLocation](https://apps.apple.com/app/id6806795118) from the App Store.
2. Open **Settings → Privacy & Security → Developer Mode**, restart when asked, and leave it on.
3. Allow Local Network the first time you open the app. Allow Location when you record a real track.
4. In **Me**, download the signed Mac app. Connect this Mac with a cable or the same Wi-Fi network, then finish pairing below.
5. After pairing, the **Simulate** tab shows the connected Mac. Tap the map, or search for an address or coordinates, to start a simulation.
6. Tap **More** in the top-right corner:
   - **Remote Control** plays a place, route, or test scenario saved on the Mac.
   - **Record Real Track** starts only after the current simulation has stopped. You can lock the phone and walk. When you finish, send the track to the Mac to replay it on the original timeline.
7. While a simulation is running, use the buttons at the bottom to pause, resume, or stop. Stopping restores the real location.

## Signed macOS app

`DevLocation.zip` in this repository is the notarized direct download. It sends coordinates to a paired iPhone or iPad through the Developer Mode location-simulation channel. Connect with a cable or over the same Wi-Fi network.

Discovered devices are on the left, the map is in the center, and simulation controls are on the right. The map has three modes:

- **Point**: hold the device at one coordinate.
- **Route**: move through waypoints. Choose walking, running, cycling, or driving, then adjust speed, looping, and GPS jitter.
- **Library**: save places, routes, and test scenarios. Scenarios cover geofence crossing, signal loss, location jumps, and stationary jitter. Play them again on the Mac or the iPhone.

### Install

1. Download [DevLocation.zip](DevLocation.zip) and unzip it.
2. Drag **DevLocation** into **Applications**.
3. The first time you open it, if macOS says the app was downloaded from the internet, click **Open**. If it is blocked, open **System Settings → Privacy & Security** and click **Open Anyway**.
4. Allow Local Network when macOS asks.

### How to use

1. Confirm that the iPhone or iPad has Developer Mode on and that the iOS app is installed.
2. Connect it to this Mac with a cable, or put both on the same Wi-Fi network. A cable is more reliable. If this Mac is already trusted, the **Trust This Computer** dialog does not appear again.
3. Open DevLocation and select the device in the sidebar.
   - **iOS 18–26**: when the phone shows **Trust This Computer**, tap **Trust**.
   - **iOS 27 or later**: open **Settings → Developer → Paired Macs**, choose DevLocation, and enter the code shown on the Mac.
4. Use the map:
   - Point mode: click to choose a location, then double-click to simulate it immediately. You can also click **Start** on the right.
   - Route mode: click to set the start, then click to add waypoints and the end. Click **Start** after at least two points. Right-click a point to delete it.
   - Right-click the map to **Simulate This Location**, **Copy Coordinates**, or **Save This Place**, and to import or export GPX.
5. Pause or resume while a simulation is running. Click **Reset** to stop it and restore the real location. The iPhone shows the same status and can stop the simulation as well.

## Links

- iOS app: <https://apps.apple.com/app/id6806795118>
- Signed macOS app: <https://github.com/strengthen/DevLocation_macOS/raw/refs/heads/main/DevLocation.zip>
- Video tutorial: <https://www.youtube.com/watch?v=gCMs-ol9C14>
- Privacy policy: <https://www.weigantech.com/applications/DevLocation/PrivacyPolicy_EN.html>
- Contact: weigantechnology@outlook.com
