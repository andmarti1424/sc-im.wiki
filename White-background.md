If you prefer white background, rather than black one, just add the following to your .scimrc file:

`color "type=DEFAULT fg=BLACK bg=WHITE"`

`color "type=HEADINGS fg=WHITE bg=BLUE"`

`color "type=WELCOME fg=BLUE bg=WHITE bold=1"`

`color "type=CELL_SELECTION fg=BLUE bg=WHITE"`

`color "type=CELL_SELECTION_SC fg=WHITE bg=BLUE"`

`color "type=NUMB fg=BLACK bg=WHITE"`

`color "type=STRG fg=RED bg=WHITE"`

`color "type=DATEF fg=MAGENTA bg=WHITE"`

`color "type=EXPRESSION fg=MAGENTA bg=WHITE"`

`color "type=INFO_MSG fg=CYAN bg=WHITE"`

`color "type=ERROR_MSG fg=RED bg=WHITE"`

`color "type=MODE fg=BLUE bg=WHITE"`

`color "type=CELL_ID fg=BLUE bg=WHITE"`

`color "type=CELL_FORMAT fg=BLACK bg=WHITE bold=1"`

`color "type=CELL_CONTENT fg=CYAN bg=WHITE bold=1"`

`color "type=INPUT fg=BLACK bg=WHITE"`

`color "type=NORMAL fg=BLACK bg=WHITE"`

`color "type=CELL_ERROR fg=RED bg=WHITE"`

`color "type=CELL_NEGATIVE fg=GREEN bg=WHITE"`

You can also add the following command:
REDEFINE_COLOR "WHITE" 1000 1000 1000
