# 🎮 FinTech City - Scratch Game
## With Proper Broadcasting & Event Handlers

## 📥 How to Load

1. Download `fintech-COMPLETE.json`
2. Go to **https://scratch.mit.edu**
3. Click **File → Load from your computer**
4. Select the file
5. Click **green flag** to start

## 🎮 Game Controls

- **Arrow Keys** — Move around the map
- **SPACE** — Enter buildings
- **ESC** — Exit buildings

## 📡 Broadcasting System

The game uses Scratch broadcasts for all events:

### Stage (Main Game)
```
when [green flag] clicked
  set [Money] to (50000)
  set [Trust] to (50)
  set [Citizens Saved] to (0)
  set [Time] to (300)
  switch backdrop to [Game Intro]

when I receive [StartGame]
  forever
    wait (5) seconds
    change [Money] by (100)

when I receive [StartGame]
  forever
    wait (1) seconds
    change [Time] by (-1)
```

### Play Button
```
when this sprite clicked
  hide
  broadcast [StartGame] and wait
```

### Instructions Button
```
when this sprite clicked
  say [INSTRUCTIONS: Arrow Keys = Move...] for (8) seconds
```

### Hack Event
```
when I receive [Hack]
  change [Money] by (-2000)
  change [Trust] by (-15)
  say [🔓 HACKERS ATTACKED! Money -2000, Trust -15] for (3) seconds
```

### Data Breach Event
```
when I receive [DataBreach]
  change [Money] by (-5000)
  change [Trust] by (-20)
  say [🚨 DATA BREACH! Money -5000, Trust -20] for (3) seconds
```

### Happy Customers Event
```
when I receive [HappyCustomers]
  change [Trust] by (10)
  change [Citizens Saved] by (2)
  say [😊 HAPPY CUSTOMERS! Trust +10, Citizens +2] for (3) seconds
```

## 📊 Game Variables

- **Money** — Starting: 50,000
- **Trust** — Starting: 50
- **Income** — 100 per 5 seconds
- **Citizens Saved** — Starting: 0
- **Time** — Starting: 300 seconds (5 minutes)

## 🎯 Win Condition

**ALL of:**
- Money ≥ 100,000
- Trust ≥ 100
- Citizens Saved ≥ 50

## 💀 Lose Conditions

**ANY of:**
- Money ≤ 0 (Bankruptcy)
- Trust ≤ 0 (Trust Collapse)
- Time ≤ 0 (Time's Up)

## 🎲 Events Triggered by Broadcasts

| Broadcast | Effect |
|-----------|--------|
| `Hack` | Money -2000, Trust -15 |
| `DataBreach` | Money -5000, Trust -20 |
| `FakeQR` | Money -2000 |
| `MarketCrash` | Money -8000 |
| `Grant` | Money +10000, Citizens +5 |
| `HappyCustomers` | Trust +10, Citizens +2 |

---

**Enjoy playing FinTech City! 🚀**
