<div align="center">

# ⛽ Mileage-Tracker

**What did the drive actually cost?**

Track every fill, switch between petrol and CNG, and see what you spent per kilometre.

**Android 7.0+** &nbsp; · &nbsp; **Works offline** &nbsp; · &nbsp; **No account** &nbsp; · &nbsp; **No ads**

### [⬇ Download the Android APK · v1.5.0 · 55.5 MB](https://github.com/1SAMAY/Mileage-Tracker/releases/download/v1.5.0/Mileage-Tracker-1.5.0.apk)

[Install](#install-on-android) &nbsp; · &nbsp; [First trip](#your-first-trip) &nbsp; · &nbsp; [Sample trip](#a-750-km-cng-trip) &nbsp; · &nbsp; [Release notes](https://github.com/1SAMAY/Mileage-Tracker/releases/tag/v1.5.0)

</div>

---

## Install on Android

1. If you already use Mileage-Tracker, open **⋮ → Backup** and save a copy of your records.
2. Download **`Mileage-Tracker-1.5.0.apk`** from the link above. The APK supports ARM64, ARMv7 and x86-64.
3. Open the APK on your phone and follow the Android installation prompts. Choose **Update** if you have the previous Mileage-Tracker test build.

> [!TIP]
> Keep your existing installation until you have a backup. Uninstalling clears the local trip database.

## Your first trip

1. **Cars → Add car** · Choose your fuels. For a dual-fuel car, select **CNG + Petrol**.
2. **＋ → Start trip** · Enter the odometer and the fuel you’re driving on. Enable **Tank is full at start** only if that tank is full. This sets the first reading without adding a purchase.
3. **Add fill** · Enter any two of price, quantity and total. The app calculates the third. Mark the tank **Full** or **Partial**.
4. **Switch fuel** · Log the odometer when the engine changes fuel. Buying petrol alone doesn’t switch the running fuel.
5. **Trips → Stations** · Compare individual stops and longer stretches. Open **Summary** for the cost of the trip, including tolls, parking and meals.

## A 750 km CNG trip

Start with a full tank at **1,000 km**. Refill to full three times at **₹80/kg** and end the trip at **1,750 km**.

```text
DISTANCE BY STRETCH             1 block = 10 km

Start → 1   ████████████████████       200 km
    1 → 2   ████████████████████████   240 km
    2 → 3   █████████████████████      210 km
    3 → End ░░░░░░░░░░                 100 km

            █ Measured   ░ Estimated
```

| Odometer | CNG used | Mileage | Fuel cost |
|:---|---:|---:|---:|
| 1,000 → 1,200 km | 7 kg | 28.57 km/kg | ₹560 |
| 1,200 → 1,440 km | 8 kg | 30.00 km/kg | ₹640 |
| 1,440 → 1,650 km | 7 kg | 30.00 km/kg | ₹560 |
| **650 km measured** | **22 kg** | **29.55 km/kg** | **₹1,760** |

**Why does the summary show ₹2,030.77 when the receipts add up to ₹1,760?** The car drove another 100 km after the last fill. At the measured average, those kilometres cost an estimated **₹270.77**. The next full fill replaces that estimate, even if it happens on a later trip.

<details>
<summary><b>How the stop-by-stop calculations work</b></summary>

- Each stretch starts and ends with a full tank of the same fuel. Add the partial fills in between and the closing fill. The opening receipt stays out of that stretch.
- For each car and fuel, average mileage is measured kilometres divided by total units used. Petrol kilometres stay out of CNG mileage.
- A trip receives its share of each stretch according to the kilometres driven on that fuel. The summary counts each kilometre once, even when the Stations view shows overlapping comparisons.
- If you missed a receipt, tick **I missed a fill** on the next entry. The affected stretch is excluded. Fix old readings in **Timeline** to recalculate the affected trips.
- Without a full petrol history, you can enter a manual km/L estimate in **Cars**. Estimates are labelled.

</details>

## Beyond the pump

| Open | What you can do |
|:---|:---|
| **Home** | Check mileage for each car and plan distance, cost or budget with the calculator. |
| **Trips** | Record fills and fuel switches between trips, reopen a trip or correct a receipt. |
| **Analysis** | Compare cars, trips and stations. Review mileage trends, monthly spending and savings on CNG kilometres. |
| **Cars** | Keep separate histories for petrol, diesel, CNG, LPG, electric and supported dual-fuel vehicles. |

## Your records stay on your phone

Mileage-Tracker stores your cars, photos, receipts and trips locally. Use **⋮ → PDF** or **CSV** to share a report. Use **Backup** to keep a copy with photos. Backup files are unencrypted, so keep them private. **Restore** replaces the records currently on the device.

<details>
<summary><b>APK details and checksum</b></summary>

| Version | Android package | Supported processors |
|:---|:---|:---|
| 1.5.0 · build 7 | `app.fueltrip.ledger` | ARM64, ARMv7, x86-64 |

This GitHub edition uses the same Android test signing certificate as the earlier test builds. It is distributed directly as an APK.

**SHA-256**

```text
9cb29b84c9d935b7fcad1985909fbc92f1c777ce78cd23068e6f08179aae429c
```

</details>

[Report a problem](https://github.com/1SAMAY/Mileage-Tracker/issues/new) · Include your Android version and steps to reproduce it. Hide plates, receipts and personal details in screenshots.
