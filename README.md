# Gam3
Haush
import pygame
import random
import time
import os

# Initialize Pygame
pygame.init()
pygame.mixer.init()  # For sound effects
WIDTH, HEIGHT = 800, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("FUKXER: Battle Royale")
font = pygame.font.SysFont("Arial", 24)
small_font = pygame.font.SysFont("Arial", 18)
clock = pygame.time.Clock()

# Colors
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
RED = (255, 0, 0)
GREEN = (0, 255, 0)
BLUE = (0, 0, 255)

# Sound effects (simple beeps)
def play_sound(type):
    if type == "loot":
        pygame.mixer.Sound(pygame.mixer.Sound(buffer=b'\x00\x00')).play()  # Placeholder beep
    elif type == "fight":
        pygame.mixer.Sound(pygame.mixer.Sound(buffer=b'\x01\x00')).play()

# Player stats
player = {
    "name": "FUKXER",
    "health": 100,
    "max_health": 100,
    "shield": 0,
    "max_shield": 100,
    "weapon": "Pistol",
    "ammo": 10,
    "inventory": ["Medkit"],
    "kills": 0,
    "location": "Drop Zone",
    "rage_boost": False,
    "vehicle": None,  # e.g., "Motorcycle"
    "allies": 0  # AI teammates
}

# Game world
zones = {
    "Drop Zone": {"enemies": 20, "loot_chance": 0.8, "x": 100, "y": 100, "color": GREEN},
    "Urban Ruins": {"enemies": 30, "loot_chance": 0.6, "x": 300, "y": 200, "color": BLUE},
    "Sewers": {"enemies": 15, "loot_chance": 0.9, "x": 500, "y": 300, "color": RED},
    "Wasteland": {"enemies": 25, "loot_chance": 0.5, "x": 600, "y": 400, "color": WHITE}
}
safe_zone_turns = 20
current_turn = 0
total_enemies = sum(zone["enemies"] for zone in zones.values())
day_night = "Day"  # Affects visibility

# Items and weapons
weapons = {
    "Pistol": {"damage": 20, "ammo_cost": 1},
    "Assault Rifle": {"damage": 35, "ammo_cost": 2},
    "Sniper": {"damage": 50, "ammo_cost": 3}
}
items = {
    "Medkit": "Restore 50 health",
    "Shield Upgrade": "Add 50 shield",
    "Grenade": "Deal 40 damage in combat",
    "Ammo Pack": "Add 20 ammo",
    "Vehicle Key": "Unlock a vehicle"
}

def draw_zone(zone_name):
    zone = zones[zone_name]
    pygame.draw.circle(screen, zone["color"], (zone["x"], zone["y"]), 50)
    text = small_font.render(zone_name, True, BLACK)
    screen.blit(text, (zone["x"] - 40, zone["y"] - 60))

def display_stats():
    screen.fill(BLACK)
    for zone in zones:
        draw_zone(zone)
    # Player icon
    pygame.draw.circle(screen, WHITE, (zones[player["location"]]["x"], zones[player["location"]]["y"]), 20)
    
    stats = [
        f"Name: {player['name']}",
        f"Health: {player['health']}/{player['max_health']} | Shield: {player['shield']}/{player['max_shield']}",
        f"Weapon: {player['weapon']} | Ammo: {player['ammo']}",
        f"Kills: {player['kills']} | Allies: {player['allies']}",
        f"Location: {player['location']} | Time: {day_night}",
        f"Enemies Left: {total_enemies - player['kills']} | Turns Left: {safe_zone_turns - current_turn}",
        f"Inventory: {', '.join(player['inventory']) if player['inventory'] else 'Empty'}"
    ]
    for i, stat in enumerate(stats):
        text = font.render(stat, True, WHITE)
        screen.blit(text, (10, 10 + i * 30))
    pygame.display.flip()

def loot():
    zone = zones[player["location"]]
    if random.random() < zone["loot_chance"]:
        loot_type = random.choice(list(items.keys()) + list(weapons.keys()))
        if loot_type in weapons:
            player["weapon"] = loot_type
            player["ammo"] += 10
            play_sound("loot")
            print(f"Looted {loot_type}!")
        else:
            player["inventory"].append(loot_type)
            play_sound("loot")
            print(f"Looted {loot_type}!")
    else:
        print("No loot found.")

def use_item(item):
    if item not in player["inventory"]:
        print("Item not in inventory!")
        return
    player["inventory"].remove(item)
    if item == "Medkit":
        heal = min(50, player["max_health"] - player["health"])
        player["health"] += heal
        print(f"Healed {heal} health.")
    elif item == "Shield Upgrade":
        shield_add = min(50, player["max_shield"] - player["shield"])
        player["shield"] += shield_add
        print(f"Added {shield_add} shield.")
    elif item == "Ammo Pack":
        player["ammo"] += 20
        print("+20 ammo.")
    elif item == "Vehicle Key":
        player["vehicle"] = "Motorcycle"
        print("Unlocked Motorcycle!")
    elif item == "Grenade":
        print("Grenade ready!")

def fight():
    global total_enemies
    enemy_health = random.randint(50, 100)
    enemy_name = random.choice(["Scavenger", "Rogue FUKXER", "Elite Sniper"])
    play_sound("fight")
    print(f"Fighting {enemy_name}! Enemy Health: {enemy_health}")
    
    grenade_used = "Grenade" in player["inventory"]
    if grenade_used:
        player["inventory"].remove("Grenade")
        enemy_health -= 40
        print("Grenade used! -40 enemy health.")
    
    while enemy_health > 0 and player["health"] > 0:
        display_stats()
        action = input("Attack, use item, flee? ").lower()
        if action == "attack":
            if player["ammo"] <= 0:
                print("Out of ammo!")
                continue
            damage = weapons[player["weapon"]]["damage"]
            if player["rage_boost"]:
                damage += 20
                player["rage_boost"] = False
            enemy_health -= damage
            player["ammo"] -= weapons[player["weapon"]]["ammo_cost"]
            print(f"Attacked! Dealt {damage}. Ammo: {player['ammo']}")
        elif action.startswith("use"):
            item = action.split(" ", 1)[1] if len(action.split()) > 1 else ""
            use_item(item)
        elif action == "flee":
            if player["vehicle"]:
                print("Escaped via vehicle!")
                return
            player["health"] -= 10
            print("Fled! -10 health.")
            return
        
        if enemy_health > 0:
            enemy_damage = random.randint(10, 30)
            if player["shield"] > 0:
                shield_absorb = min(enemy_damage, player["shield"])
                player["shield"] -= shield_absorb
                enemy_damage -= shield_absorb
            player["health"] -= enemy_damage
            print(f"Enemy hit! You take {enemy_damage} damage.")
    
    if player["health"] > 0:
        player["kills"] += 1
        total_enemies -= 1
        print(f"Defeated {enemy_name}!")
        loot()
    else:
        print("Defeated!")

def rage_event():
    events = ["Bloodlust: +100 ammo!", "Hellfire: +20 damage next!", "Ally Join: +1 teammate!"]
    event = random.choice(events)
    print(f"RAGE EVENT: {event}")
    if "Bloodlust" in event:
        player["ammo"] += 100
    elif "Hellfire" in event:
        player["rage_boost"] = True
    elif "Ally" in event:
        player["allies"] += 1

def move_zone():
    available = [z for z in zones if z != player["location"]]
    print(f"Move to: {', '.join(available)}")
    new_zone = input("Zone: ").title()
    if new_zone in available:
        player["location"] = new_zone
        print(f"Moved to {new_zone}.")
    else:
        print("Invalid.")

def shop():
    print("Shop: Buy items with kills (1 kill = 1 item).")
    if player["kills"] > 0:
        buy = input("Buy Medkit, Shield Upgrade, or Grenade? ").title()
        if buy in items and player["kills"] >= 1:
            player["inventory"].append(buy)
            player["kills"] -= 1
            print(f"Bought {buy}!")
        else:
            print("Not enough kills or invalid item.")
    else:
        print("No kills to spend.")

def save_game():
    with open("fukxer_save.txt", "w") as f:
        f.write(str(player))
    print("Game saved!")

def load_game():
    if os.path.exists("fukxer_save.txt"):
        with open("fukxer_save.txt", "r") as f:
            global player
            player = eval(f.read())
        print("Game loaded!")
    else:
        print("No save found.")

def main():
    print("FUKXER: Perfect Battle Royale!")
    player["name"] = input("Enter name: ") or "FUKXER"
    mode = input("Mode: Solo or Duo? ").lower()
    if mode == "duo":
        player["allies"] = 1
    
    running = True
    while running and current_turn < safe_zone_turns and player["health"] > 0 and total_enemies > 0:
        current_turn += 1
        day_night = "Night" if current_turn % 5 == 0 else "Day"
        display_stats()
        
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
        
        action = input("Action: loot/fight/move/use [item]/shop/save/load/status/quit: ").lower()
        if action == "loot":
            loot()
        elif action == "fight":
            fight()
        elif action == "move":
            move_zone()
        elif action.startswith("use"):
            item = action.split(" ", 1)[1] if len(action.split()) > 1 else ""
            use_item(item)
        elif action == "shop":
            shop()
        elif action == "save":
            save_game()
        elif action == "load":
            load_game()
        elif action == "status":
            display_stats()
        elif action == "quit":
            running = False
        else:
            print("Invalid.")
        
        if random.random() < 0.25:
            rage_event()
        
        clock.tick(30)
    
    if player["health"] > 0 and total_enemies <= 0:
        print(f"Victory! {player['name']} wins with {player['kills']} kills!")
    else:
        print(f"Game over. Survived {current_turn} turns.")
    pygame.quit()

if __name__ == "__main__":
    main()
