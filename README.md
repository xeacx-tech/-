import pygame
import random

# ----------------------------
# Настройки игры
# ----------------------------
SCREEN_WIDTH = 400
SCREEN_HEIGHT = 600
GRID_WIDTH = 10
GRID_HEIGHT = 20
BLOCK_SIZE = 30

PLAY_WIDTH = GRID_WIDTH * BLOCK_SIZE
PLAY_HEIGHT = GRID_HEIGHT * BLOCK_SIZE

TOP_LEFT_X = (SCREEN_WIDTH - PLAY_WIDTH) // 2
TOP_LEFT_Y = SCREEN_HEIGHT - PLAY_HEIGHT - 10

FPS = 60

# Цвета
BLACK = (0, 0, 0)
GRAY = (40, 40, 40)
WHITE = (255, 255, 255)
RED = (220, 20, 60)
GREEN = (50, 205, 50)
BLUE = (65, 105, 225)
CYAN = (0, 255, 255)
YELLOW = (255, 215, 0)
ORANGE = (255, 140, 0)
PURPLE = (138, 43, 226)

# ----------------------------
# Фигуры
# ----------------------------
S = [
    [".....",
     ".....",
     "..00.",
     ".00..",
     "....."],
    [".....",
     "..0..",
     "..00.",
     "...0.",
     "....."]
]

Z = [
    [".....",
     ".....",
     ".00..",
     "..00.",
     "....."],
    [".....",
     "..0..",
     ".00..",
     ".0...",
     "....."]
]

I = [
    ["..0..",
     "..0..",
     "..0..",
     "..0..",
     "....."],
    [".....",
     "0000.",
     ".....",
     ".....",
     "....."]
]

O = [
    [".....",
     ".....",
     ".00..",
     ".00..",
     "....."]
]

J = [
    [".....",
     ".0...",
     ".000.",
     ".....",
     "....."],
    [".....",
     "..00.",
     "..0..",
     "..0..",
     "....."],
    [".....",
     ".....",
     ".000.",
     "...0.",
     "....."],
    [".....",
     "..0..",
     "..0..",
     ".00..",
     "....."]
]

L = [
    [".....",
     "...0.",
     ".000.",
     ".....",
     "....."],
    [".....",
     "..0..",
     "..0..",
     "..00.",
     "....."],
    [".....",
     ".....",
     ".000.",
     ".0...",
     "....."],
    [".....",
     ".00..",
     "..0..",
     "..0..",
     "....."]
]

T = [
    [".....",
     "..0..",
     ".000.",
     ".....",
     "....."],
    [".....",
     "..0..",
     "..00.",
     "..0..",
     "....."],
    [".....",
     ".....",
     ".000.",
     "..0..",
     "....."],
    [".....",
     "..0..",
     ".00..",
     "..0..",
     "....."]
]

SHAPES = [S, Z, I, O, J, L, T]
SHAPE_COLORS = [GREEN, RED, CYAN, YELLOW, BLUE, ORANGE, PURPLE]


class Piece:
    def __init__(self, x, y, shape):
        self.x = x
        self.y = y
        self.shape = shape
        self.color = SHAPE_COLORS[SHAPES.index(shape)]
        self.rotation = 0


def create_grid(locked_positions=None):
    if locked_positions is None:
        locked_positions = {}

    grid = [[BLACK for _ in range(GRID_WIDTH)] for _ in range(GRID_HEIGHT)]

    for y in range(GRID_HEIGHT):
        for x in range(GRID_WIDTH):
            if (x, y) in locked_positions:
                grid[y][x] = locked_positions[(x, y)]

    return grid


def convert_shape_format(piece):
    positions = []
    shape_layout = piece.shape[piece.rotation % len(piece.shape)]

    for i, line in enumerate(shape_layout):
        row = list(line)
        for j, column in enumerate(row):
            if column == "0":
                positions.append((piece.x + j, piece.y + i))

    # Сдвиг, чтобы фигуры корректно вставали в сетку
    positions = [(x - 2, y - 4) for x, y in positions]
    return positions


def valid_space(piece, grid):
    accepted_positions = [
        (x, y)
        for y in range(GRID_HEIGHT)
        for x in range(GRID_WIDTH)
        if grid[y][x] == BLACK
    ]

    formatted = convert_shape_format(piece)

    for pos in formatted:
        x, y = pos
        if y > -1 and (x, y) not in accepted_positions:
            return False
        if x < 0 or x >= GRID_WIDTH or y >= GRID_HEIGHT:
            return False

    return True


def check_lost(positions):
    for _, y in positions:
        if y < 1:
            return True
    return False


def get_shape():
    return Piece(5, 0, random.choice(SHAPES))


def draw_text_middle(surface, text, size, color):
    font = pygame.font.SysFont("arial", size, bold=True)
    label = font.render(text, True, color)

    surface.blit(
        label,
        (
            TOP_LEFT_X + PLAY_WIDTH / 2 - label.get_width() / 2,
            TOP_LEFT_Y + PLAY_HEIGHT / 2 - label.get_height() / 2
        )
    )


def draw_grid(surface, grid):
    for y in range(GRID_HEIGHT):
        pygame.draw.line(
            surface, GRAY,
            (TOP_LEFT_X, TOP_LEFT_Y + y * BLOCK_SIZE),
            (TOP_LEFT_X + PLAY_WIDTH, TOP_LEFT_Y + y * BLOCK_SIZE)
        )
        for x in range(GRID_WIDTH):
            pygame.draw.line(
                surface, GRAY,
                (TOP_LEFT_X + x * BLOCK_SIZE, TOP_LEFT_Y),
                (TOP_LEFT_X + x * BLOCK_SIZE, TOP_LEFT_Y + PLAY_HEIGHT)
            )


def clear_rows(grid, locked):
    cleared = 0

    for y in range(GRID_HEIGHT - 1, -1, -1):
        row = grid[y]
        if BLACK not in row:
            cleared += 1

            for x in range(GRID_WIDTH):
                try:
                    del locked[(x, y)]
                except KeyError:
                    pass

    if cleared > 0:
        # Опускаем всё выше вниз
        for key in sorted(list(locked), key=lambda k: k[1], reverse=True):
            x, y = key
            if y < GRID_HEIGHT:
                shift = 0
                for row_y in range(y + 1, y + 1 + cleared):
                    if row_y < GRID_HEIGHT and all(grid[row_y][col] != BLACK for col in range(GRID_WIDTH)):
                        shift += 1

                # Более надежный способ сдвига
        for _ in range(cleared):
            for key in sorted(list(locked), key=lambda k: k[1], reverse=True):
                x, y = key
                below_row_full = False
                if y < GRID_HEIGHT - 1:
                    if all(grid[y + 1][col] != BLACK for col in range(GRID_WIDTH)):
                        below_row_full = True
                if below_row_full:
                    color = locked.pop((x, y))
                    locked[(x, y + 1)] = color

        # Универсальный пересчет после очистки
        new_locked = {}
        for y in range(GRID_HEIGHT - 1, -1, -1):
            if BLACK not in grid[y]:
                continue

        rows_to_remove = [y for y in range(GRID_HEIGHT) if BLACK not in grid[y]]

        if rows_to_remove:
            for (x, y), color in locked.items():
                shift = sum(1 for row in rows_to_remove if y < row)
                if y not in rows_to_remove:
                    new_locked[(x, y + shift)] = color
            locked.clear()
            locked.update(new_locked)

    return cleared


def draw_next_shape(piece, surface):
    font = pygame.font.SysFont("arial", 24, bold=True)
    label = font.render("Следующая", True, WHITE)

    sx = TOP_LEFT_X + PLAY_WIDTH + 20
    sy = TOP_LEFT_Y + 100

    shape_layout = piece.shape[piece.rotation % len(piece.shape)]

    surface.blit(label, (sx, sy - 40))

    for i, line in enumerate(shape_layout):
        row = list(line)
        for j, column in enumerate(row):
            if column == "0":
                pygame.draw.rect(
                    surface,
                    piece.color,
                    (sx + j * BLOCK_SIZE, sy + i * BLOCK_SIZE, BLOCK_SIZE, BLOCK_SIZE),
                    border_radius=4
                )


def draw_window(surface, grid, score=0):
    surface.fill(BLACK)

    title_font = pygame.font.SysFont("arial", 34, bold=True)
    score_font = pygame.font.SysFont("arial", 24, bold=True)

    title = title_font.render("ТЕТРИС", True, WHITE)
    score_label = score_font.render(f"Счёт: {score}", True, WHITE)

    surface.blit(title, (SCREEN_WIDTH / 2 - title.get_width() / 2, 20))
    surface.blit(score_label, (20, 70))

    for y in range(GRID_HEIGHT):
        for x in range(GRID_WIDTH):
            pygame.draw.rect(
                surface,
                grid[y][x],
                (
                    TOP_LEFT_X + x * BLOCK_SIZE,
                    TOP_LEFT_Y + y * BLOCK_SIZE,
                    BLOCK_SIZE,
                    BLOCK_SIZE
                ),
                border_radius=3
            )

    draw_grid(surface, grid)

    pygame.draw.rect(
        surface,
        WHITE,
        (TOP_LEFT_X, TOP_LEFT_Y, PLAY_WIDTH, PLAY_HEIGHT),
        4
    )


def main():
    locked_positions = {}
    grid = create_grid(locked_positions)

    change_piece = False
    run = True
    current_piece = get_shape()
    next_piece = get_shape()
    clock = pygame.time.Clock()

    fall_time = 0
    fall_speed = 0.5
    level_time = 0
    score = 0

    while run:
        grid = create_grid(locked_positions)
        fall_time += clock.get_rawtime()
        level_time += clock.get_rawtime()
        clock.tick(FPS)

        # Ускорение игры со временем
        if level_time / 1000 > 15:
            level_time = 0
            if fall_speed > 0.12:
                fall_speed -= 0.03

        if fall_time / 1000 > fall_speed:
            fall_time = 0
            current_piece.y += 1
            if not valid_space(current_piece, grid) and current_piece.y > 0:
                current_piece.y -= 1
                change_piece = True

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                run = False
                pygame.quit()
                return

            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_LEFT:
                    current_piece.x -= 1
                    if not valid_space(current_piece, grid):
                        current_piece.x += 1

                elif event.key == pygame.K_RIGHT:
                    current_piece.x += 1
                    if not valid_space(current_piece, grid):
                        current_piece.x -= 1

                elif event.key == pygame.K_DOWN:
                    current_piece.y += 1
                    if not valid_space(current_piece, grid):
                        current_piece.y -= 1

                elif event.key == pygame.K_UP:
                    current_piece.rotation += 1
                    if not valid_space(current_piece, grid):
                        current_piece.rotation -= 1

                elif event.key == pygame.K_SPACE:
                    # Жёсткое падение
                    while valid_space(current_piece, grid):
                        current_piece.y += 1
                    current_piece.y -= 1
                    change_piece = True

        shape_pos = convert_shape_format(current_piece)

        for x, y in shape_pos:
            if y > -1:
                grid[y][x] = current_piece.color

        if change_piece:
            for pos in shape_pos:
                locked_positions[pos] = current_piece.color

            current_piece = next_piece
            next_piece = get_shape()
            change_piece = False

            # Пересоздаем grid перед очисткой строк
            grid = create_grid(locked_positions)
            cleared = clear_rows(grid, locked_positions)
            score += cleared * 100

        draw_window(pygame.display.get_surface(), grid, score)
        draw_next_shape(next_piece, pygame.display.get_surface())
        pygame.display.update()

        if check_lost(locked_positions):
            draw_text_middle(pygame.display.get_surface(), "Ты проиграл", 36, RED)
            pygame.display.update()
            pygame.time.delay(2000)
            run = False

    pygame.quit()


def main_menu():
    pygame.init()
    pygame.display.set_caption("Тетрис")
    win = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))

    waiting = True
    while waiting:
        win.fill(BLACK)
        draw_text_middle(win, "Нажми любую кнопку", 30, WHITE)
        pygame.display.update()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                waiting = False
                pygame.quit()
                return

            if event.type == pygame.KEYDOWN:
                main()
                waiting = False


if __name__ == "__main__":
    main_menu()
