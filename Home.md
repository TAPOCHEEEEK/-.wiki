import pygame
import random

# Инициализация
pygame.init()

# Параметры окна
width = 800
height = 600
win = pygame.display.set_mode((width, height))
pygame.display.set_caption("Пинг-понг")

# Параметры ракеток
paddle_width = 15
paddle_height = 100
paddle_speed = 0.5
left_paddle_x = 50
left_paddle_y = height / 2 - paddle_height / 2
right_paddle_x = width - 50 - paddle_width
right_paddle_y = height / 2 - paddle_height / 2

# Параметры мяча
ball_width = 15
ball_x = width / 2 - ball_width / 2
ball_y = height / 2 - ball_width / 2
ball_speed_x = 0.3
ball_speed_y = 0.3

# Основной цикл игры
running = True
clock = pygame.time.Clock()
while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # Управление ракетками
    keys = pygame.key.get_pressed()
    if keys[pygame.K_w] and left_paddle_y > 0:
        left_paddle_y -= paddle_speed
    if keys[pygame.K_s] and left_paddle_y < height - paddle_height:
        left_paddle_y += paddle_speed
    if keys[pygame.K_UP] and right_paddle_y > 0:
        right_paddle_y -= paddle_speed
    if keys[pygame.K_DOWN] and right_paddle_y < height - paddle_height:
        right_paddle_y += paddle_speed

# Перемещение мяча
    ball_x += ball_speed_x
    ball_y += ball_speed_y

    # Отскок от стен
    if ball_y <= 0 or ball_y >= height - ball_width:
        ball_speed_y = -ball_speed_y  

    # Отскок от ракеток
    if ball_x <= left_paddle_x + paddle_width and left_paddle_y <= ball_y <= left_paddle_y + paddle_height:
        ball_speed_x = -ball_speed_x  
    elif ball_x >= right_paddle_x - ball_width and right_paddle_y <= ball_y <= right_paddle_y + paddle_height:
        ball_speed_x = -ball_speed_x
    
    # Проверка на выход за границы поля
    if ball_x < 0 or ball_x > width:
        # Перезапуск мяча
        ball_x = width / 2 - ball_width / 2
        ball_y = height / 2 - ball_width / 2
        ball_speed_x = 0.3 if random.randint(0, 1) == 0 else -0.3
        ball_speed_y = 0.3 if random.randint(0, 1) == 0 else -0.3

    # Отрисовка экрана
    win.fill((0, 0, 0))
    pygame.draw.rect(win, (255, 255, 255), (left_paddle_x, left_paddle_y, paddle_width, paddle_height))
    pygame.d
