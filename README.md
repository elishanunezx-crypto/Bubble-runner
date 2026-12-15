# Bubble-runner
a cool game where you have to collect oxygen bubbles to survive

import asyncio
import pygame
import random
import math

pygame.init()

# WINDOW
WIDTH = 800
HEIGHT = 600

screen = pygame.display.set_mode((WIDTH, HEIGHT), pygame.SCALED)
pygame.display.set_caption("Bubble Runner")

clock = pygame.time.Clock()

font = pygame.font.Font(None, 36)
big_font = pygame.font.Font(None, 80)

# COLORS
WATER = (35, 145, 190)
DEEP_WATER = (15, 85, 135)
GROUND = (35, 95, 75)

WHITE = (255, 255, 255)
BLACK = (15, 25, 30)

SKIN = (210, 160, 110)
SUIT = (220, 40, 50)
HAIR = (45, 30, 25)

GREEN = (30, 210, 100)
YELLOW = (240, 200, 40)
RED = (230, 50, 50)

BUBBLE_COLOR = (150, 240, 255)
FISH_COLOR = (255, 150, 40)
SHARK_COLOR = (100, 110, 120)

# PLAYER
player_x = 100
player_y = 470

player_speed = 5
player_velocity_y = 0
gravity = 0.5

ground_y = 520

# OXYGEN
oxygen = 100
oxygen_drain = 5
oxygen_restore = 25

# SCORE
score = 0

# BUBBLES
bubbles = []

for i in range(6):
    bubbles.append([
        random.randint(50, 750),
        random.randint(70, 450),
        random.uniform(-1, 1),
        random.uniform(-1, 1)
    ])

# FISH
fish = []

for i in range(5):
    fish.append([
        random.randint(0, 800),
        random.randint(100, 450),
        random.uniform(1.5, 3)
    ])

# SHARKS
sharks = []

for i in range(3):
    sharks.append([
        random.randint(850, 1800),
        random.randint(100, 450),
        random.uniform(2.5, 4)
    ])

# DECORATIONS
seaweed = []

for i in range(16):
    seaweed.append([
        random.randint(0, 800),
        random.randint(35, 85)
    ])

corals = []

for i in range(10):
    corals.append([
        random.randint(0, 800),
        random.randint(8, 25),
        random.choice([
            (230, 90, 120),
            (240, 140, 70),
            (180, 100, 220),
            (240, 190, 80)
        ])
    ])

rocks = []

for i in range(12):
    rocks.append([
        random.randint(0, 800),
        random.randint(15, 35)
    ])

animation_time = 0


# DRAW BACKGROUND
def draw_background():
    screen.fill(WATER)

    # Darker water near the bottom
    for i in range(8):
        color = (
            35 - i * 2,
            145 - i * 5,
            190 - i * 5
        )

        pygame.draw.rect(
            screen,
            color,
            (0, 350 + i * 22, WIDTH, 22)
        )

    # Sunlight rays
    for i in range(5):
        ray_x = 80 + i * 160

        pygame.draw.polygon(
            screen,
            (75, 175, 205),
            [
                (ray_x, 0),
                (ray_x + 35, 0),
                (ray_x + 110, 500),
                (ray_x + 65, 500)
            ]
        )

    # Ground
    pygame.draw.rect(
        screen,
        GROUND,
        (0, ground_y, WIDTH, 80)
    )

    # Rocks
    for x, size in rocks:
        pygame.draw.ellipse(
            screen,
            (90, 105, 100),
            (x, ground_y - size // 2, size * 2, size)
        )

    # Seaweed
    for x, height in seaweed:
        wave = math.sin(animation_time * 2 + x) * 9

        pygame.draw.line(
            screen,
            (20, 125, 65),
            (x, ground_y),
            (x + wave, ground_y - height),
            6
        )

        pygame.draw.line(
            screen,
            (40, 155, 75),
            (x + wave, ground_y - height),
            (x + wave + 5, ground_y - height - 25),
            4
        )

    # Coral
    for x, width, color in corals:
        pygame.draw.line(
            screen,
            color,
            (x, ground_y),
            (x, ground_y - width * 2),
            5
        )

        pygame.draw.line(
            screen,
            color,
            (x, ground_y - width),
            (x - 12, ground_y - width * 2),
            4
        )

        pygame.draw.line(
            screen,
            color,
            (x, ground_y - width),
            (x + 12, ground_y - width * 2),
            4
        )


# DRAW PLAYER
def draw_player(x, y, swimming):
    x = int(x)
    y = int(y)

    if swimming:
        arm = math.sin(animation_time * 10) * 9
        leg = math.sin(animation_time * 10) * 6
        body = math.sin(animation_time * 10) * 2
    else:
        arm = 0
        leg = 0
        body = 0

    y += int(body)

    # Legs
    pygame.draw.line(
        screen, SKIN,
        (x + 21, y + 40),
        (x + 15 + int(leg), y + 49), 7
    )

    pygame.draw.line(
        screen, SKIN,
        (x + 33, y + 40),
        (x + 39 - int(leg), y + 49), 7
    )

    # Suit
    pygame.draw.rect(
        screen, SUIT,
        (x + 16, y + 22, 22, 20),
        border_radius=5
    )

    # Arms
    pygame.draw.line(
        screen, SKIN,
        (x + 18, y + 27),
        (x + 5, y + 35 + int(arm)), 6
    )

    pygame.draw.line(
        screen, SKIN,
        (x + 37, y + 27),
        (x + 45, y + 35 - int(arm)), 6
    )

    # Head
    pygame.draw.circle(
        screen, SKIN,
        (x + 27, y + 9), 12
    )

    # Hair
    pygame.draw.arc(
        screen, HAIR,
        (x + 15, y - 4, 24, 22),
        0, 3.14, 5
    )

    # Eye
    pygame.draw.circle(
        screen, BLACK,
        (x + 32, y + 8), 2
    )


# DRAW FISH
def draw_fish(x, y):
    x = int(x)
    y = int(y)

    pygame.draw.ellipse(
        screen,
        FISH_COLOR,
        (x, y, 45, 25)
    )

    pygame.draw.polygon(
        screen,
        FISH_COLOR,
        [
            (x + 45, y + 12),
            (x + 60, y + 2),
            (x + 60, y + 22)
        ]
    )

    pygame.draw.circle(
        screen,
        BLACK,
        (x + 9, y + 9),
        3
    )


# DRAW SHARK
def draw_shark(x, y, timer):
    x = int(x)
    y = int(y)

    tail = math.sin(timer * 12 + x) * 8

    # Body
    pygame.draw.ellipse(
        screen,
        SHARK_COLOR,
        (x, y, 75, 35)
    )

    # Tail
    pygame.draw.polygon(
        screen,
        SHARK_COLOR,
        [
            (x + 70, y + 17),
            (x + 90, y + 2 + int(tail)),
            (x + 90, y + 32 - int(tail))
        ]
    )

    # Top fin
    pygame.draw.polygon(
        screen,
        SHARK_COLOR,
        [
            (x + 30, y + 5),
            (x + 45, y - 12),
            (x + 55, y + 5)
        ]
    )

    # Bottom fin
    pygame.draw.polygon(
        screen,
        SHARK_COLOR,
        [
            (x + 35, y + 28),
            (x + 50, y + 43),
            (x + 55, y + 28)
        ]
    )

    # Eye
    pygame.draw.circle(
        screen,
        BLACK,
        (x + 12, y + 12),
        4
    )

    # Mouth
    pygame.draw.line(
        screen,
        BLACK,
        (x + 5, y + 27),
        (x + 25, y + 27),
        2
    )


# OXYGEN BAR
def draw_oxygen():
    title = font.render("OXYGEN", True, WHITE)
    screen.blit(title, (25, 20))

    pygame.draw.rect(
        screen,
        (40, 60, 80),
        (25, 60, 250, 25),
        border_radius=8
    )

    if oxygen > 50:
        color = GREEN
    elif oxygen > 25:
        color = YELLOW
    else:
        color = RED

    width = int(246 * oxygen / 100)

    if width > 0:
        pygame.draw.rect(
            screen,
            color,
            (27, 62, width, 21),
            border_radius=6
        )

    percentage = font.render(
        str(int(oxygen)) + "%",
        True,
        WHITE
    )

    screen.blit(percentage, (290, 55))


# RESET GAME
def reset_game():
    global player_x, player_y
    global player_velocity_y
    global oxygen, score
    global fish, sharks, bubbles
    global animation_time

    player_x = 100
    player_y = 470
    player_velocity_y = 0

    oxygen = 100
    score = 0
    animation_time = 0

    bubbles = []

    for i in range(6):
        bubbles.append([
            random.randint(50, 750),
            random.randint(70, 450),
            random.uniform(-1, 1),
            random.uniform(-1, 1)
        ])

    fish = []

    for i in range(5):
        fish.append([
            random.randint(0, 800),
            random.randint(100, 450),
            random.uniform(1.5, 3)
        ])

    sharks = []

    for i in range(3):
        sharks.append([
            random.randint(850, 1800),
            random.randint(100, 450),
            random.uniform(2.5, 4)
        ])


# MAIN GAME
async def main():
    global player_x, player_y
    global player_velocity_y
    global oxygen, score
    global animation_time

    running = True
    game_over = False

    while running:
        dt = clock.tick(60) / 1000
        frame_scale = 60 * dt

        animation_time += dt

        draw_background()

        # EVENTS
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False

            if game_over and event.type == pygame.KEYDOWN:
                if event.key == pygame.K_r:
                    reset_game()
                    game_over = False

                if event.key == pygame.K_q:
                    running = False

        if not game_over:

            # OXYGEN
            oxygen -= oxygen_drain * dt
            oxygen = max(0, oxygen)

            if oxygen <= 0:
                game_over = True

            keys = pygame.key.get_pressed()

            # PLAYER MOVEMENT
            if keys[pygame.K_d]:
                player_x += player_speed * frame_scale

            if keys[pygame.K_a]:
                player_x -= player_speed * frame_scale

            player_x = max(0, min(player_x, 760))

            swimming = keys[pygame.K_SPACE]

            if swimming:
                player_velocity_y = -4.5
            else:
                player_velocity_y += gravity * frame_scale

            player_y += player_velocity_y * frame_scale

            if player_y < 0:
                player_y = 0
                player_velocity_y = 0

            if player_y + 50 >= ground_y:
                player_y = ground_y - 50
                player_velocity_y = 0

            # PLAYER COLLISION
            player_rect = pygame.Rect(
                int(player_x),
                int(player_y),
                40,
                50
            )

            # MOVE BUBBLES
            for bubble in bubbles:
                bubble[0] += bubble[2] * frame_scale
                bubble[1] += bubble[3] * frame_scale

                if bubble[0] < 15 or bubble[0] > 785:
                    bubble[2] *= -1

                if bubble[1] < 15 or bubble[1] > 500:
                    bubble[3] *= -1

                bubble_rect = pygame.Rect(
                    int(bubble[0] - 15),
                    int(bubble[1] - 15),
                    30,
                    30
                )

                if player_rect.colliderect(bubble_rect):
                    oxygen = min(100, oxygen + oxygen_restore)
                    score += 10

                    bubble[0] = random.randint(50, 750)
                    bubble[1] = random.randint(70, 450)

            # MOVE FISH
            for fish_item in fish:
                fish_item[0] -= fish_item[2] * frame_scale

                if fish_item[0] < -60:
                    fish_item[0] = random.randint(850, 1500)
                    fish_item[1] = random.randint(100, 450)

            # MOVE SHARKS
            for shark in sharks:
                shark[0] -= shark[2] * frame_scale

                if shark[0] < -100:
                    shark[0] = random.randint(850, 1800)
                    shark[1] = random.randint(100, 450)

                shark_rect = pygame.Rect(
                    int(shark[0]),
                    int(shark[1]),
                    90,
                    35
                )

                if player_rect.colliderect(shark_rect):
                    game_over = True

            # DRAW BUBBLES
            for bubble in bubbles:
                pygame.draw.circle(
                    screen,
                    BUBBLE_COLOR,
                    (int(bubble[0]), int(bubble[1])),
                    15,
                    2
                )

                pygame.draw.circle(
                    screen,
                    WHITE,
                    (int(bubble[0] - 5), int(bubble[1] - 5)),
                    4
                )

            # DRAW FISH
            for fish_item in fish:
                draw_fish(fish_item[0], fish_item[1])

            # DRAW SHARKS
            for shark in sharks:
                draw_shark(
                    shark[0],
                    shark[1],
                    animation_time
                )

            # DRAW PLAYER
            draw_player(
                player_x,
                player_y,
                swimming
            )

        # HUD
        draw_oxygen()

        score_text = font.render(
            "SCORE: " + str(score),
            True,
            WHITE
        )

        screen.blit(score_text, (620, 25))

        # GAME OVER
        if game_over:
            overlay = pygame.Surface((WIDTH, HEIGHT))
            overlay.set_alpha(150)
            overlay.fill(BLACK)
            screen.blit(overlay, (0, 0))

            game_over_text = big_font.render(
                "GAME OVER",
                True,
                WHITE
            )

            score_end = font.render(
                "Final Score: " + str(score),
                True,
                WHITE
            )

            restart_text = font.render(
                "Press R to restart",
                True,
                WHITE
            )

            quit_text = font.render(
                "Press Q to quit",
                True,
                WHITE
            )

            screen.blit(
                game_over_text,
                (400 - game_over_text.get_width() // 2, 200)
            )

            screen.blit(
                score_end,
                (400 - score_end.get_width() // 2, 290)
            )

            screen.blit(
                restart_text,
                (400 - restart_text.get_width() // 2, 340)
            )

            screen.blit(
                quit_text,
                (400 - quit_text.get_width() // 2, 380)
            )

        pygame.display.flip()

        await asyncio.sleep(0)

    pygame.quit()


asyncio.run(main())
