# Bubble-runner
a cool game where you have to collect oxygen bubbles to survive

import asyncio
import pygame

pygame.init()

# Create the game window
screen = pygame.display.set_mode((800, 600), pygame.SCALED)
pygame.display.set_caption("Bubble Runner")

# Game clock
clock = pygame.time.Clock()

# Colors
WATER = (40, 170, 200)
GROUND = (30, 100, 80)
PLAYER_COLOR = (150, 80, 40)
BUBBLE_COLOR = (100, 230, 255)

# Player settings
player_x = 100
player_y = 470

player_speed = 5
player_velocity_y = 0

gravity = 0.5
jump_strength = -12

# Ground settings
ground_y = 520

# Bubble settings
bubble_x = 400
bubble_y = 400
bubble_radius = 15

# Game loop
async def main():
    global player_x, player_y
    global player_velocity_y, bubble_x

    running = True

    while running:
        # Calculate time
        dt = clock.tick(60) / 1000

        # Fill background
        screen.fill(WATER)

        # Check events
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False

        # Gravity
        player_velocity_y += gravity * 60 * dt
        player_y += player_velocity_y * 60 * dt

        # Ground collision
        if player_y + 50 >= ground_y:
            player_y = ground_y - 50
            player_velocity_y = 0

        # Keyboard controls
        keys = pygame.key.get_pressed()

        if keys[pygame.K_d]:
            player_x += player_speed * 60 * dt

        if keys[pygame.K_a]:
            player_x -= player_speed * 60 * dt

        # Keep player inside screen
        player_x = max(0, min(player_x, 760))

        # Jump
        if keys[pygame.K_SPACE] and player_y == ground_y - 50:
            player_velocity_y = jump_strength

        # Draw ground
        pygame.draw.rect(
            screen,
            GROUND,
            (0, ground_y, 800, 80)
        )

        # Draw bubble
        if bubble_x >= 0:
            pygame.draw.circle(
                screen,
                BUBBLE_COLOR,
                (bubble_x, bubble_y),
                bubble_radius
            )

        # Player collision rectangle
        player_rect = pygame.Rect(
            player_x, player_y, 40, 50
        )

        # Bubble collision rectangle
        bubble_rect = pygame.Rect(
            bubble_x - bubble_radius,
            bubble_y - bubble_radius,
            bubble_radius * 2,
            bubble_radius * 2
        )

        # Collect bubble
        if bubble_x >= 0 and player_rect.colliderect(bubble_rect):
            bubble_x = -100

        # Draw player
        pygame.draw.rect(
            screen,
            PLAYER_COLOR,
            (player_x, player_y, 40, 50)
        )

        # Update display
        pygame.display.flip()

        # Let browser process the game
        await asyncio.sleep(0)

    pygame.quit()


asyncio.run(main())

