# Bubble-runner
a cool game where you have to collect oxygen bubbles to survive

import pygame

pygame.init()

# Create the game window
screen = pygame.display.set_mode((800, 600))
pygame.display.set_caption("Bubble Runner")

# Game clock
clock = pygame.time.Clock()

# Colors
WATER = (40, 170, 200)
GROUND = (30, 100, 80)
PLAYER_COLOR = (150, 80, 40)

# Player settings
player_x = 100
player_y = 470
#bubble settings
bubble_x = 400
bubble_y = 400
bubble_radius = 15

player_speed = 5
player_velocity_y = 0

gravity = 0.5
jump_strength = -12

running = True

# Main game loop
while running:

    # Calculate time between frames
    dt = clock.tick(60) / 1000

    # Draw background
    screen.fill(WATER)

    # Check for events
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # Gravity
    player_velocity_y += gravity * 60 * dt
    player_y += player_velocity_y * 60 * dt

    # Ground collision
    if player_y + 50 >= 520:
        player_y = 470
        player_velocity_y = 0

    # Keyboard controls
    keys = pygame.key.get_pressed()

    if keys[pygame.K_d]:
        player_x += player_speed * 60 * dt

    if keys[pygame.K_a]:
        player_x -= player_speed * 60 * dt

    # Jump
    if keys[pygame.K_SPACE] and player_y == 470:
        player_velocity_y = jump_strength

    # Draw ground
    pygame.draw.rect(screen, GROUND, (0, 520, 800, 80))

    #draw bubble
    pygame.draw.circle(screen, (100, 230, 255), (bubble_x, bubble_y), bubble_radius)

    #collection bubble
    player_rect = pygame.Rect(player_x, player_y, 40, 50)

    bubble_rect = pygame.Rect(
        bubble_x - bubble_radius,
        bubble_y - bubble_radius,
        bubble_radius * 2,
        bubble_radius * 2
    )

    if player_rect.colliderect(bubble_rect):
        bubble_x = -100 # move bubble off screen when collected
    

    # Draw player
    pygame.draw.rect(screen, PLAYER_COLOR, (player_x, player_y, 40, 50))

    # Update screen
    pygame.display.flip()

pygame.quit()
