###These are my neovim kaybinds that I use for coding c++

auto-Closing Pairs (Insert Mode)
These bindings automatically insert a closing character and place your cursor back inside the brackets or quotes.
* **`"`**: Automatically inserts a closing double quote (`""`) and moves the cursor inside.
* **`'`**: Automatically inserts a closing single quote (`''`) and moves the cursor inside.
* **`(`**: Automatically inserts a closing parenthesis (`()`) and moves the cursor inside.
* **`[`**: Automatically inserts a closing square bracket (`[]`) and moves the cursor inside.
* **`{`**: Automatically inserts a closing curly brace (`{}`) and moves the cursor inside.

C++ development & LSP navigation (normal mode)
* **`gd`**: Go to Definition — Jumps directly to where the function, class, or variable under the cursor is defined.
* **`gD`**: Go to Declaration — Jumps to the signature declaration of the item under your cursor (usually in header file).
* **`K`**: hover documentation — Shows a pop-up window with type information, signatures, and documentation for the item
* **`<leader>ca`**: Code Action — Opens a menu of quick-fixes, auto-imports, or refactoring options for the line
* **`<leader>rn`**: Smart Rename — Safely renames the variable or function under your cursor across your entire project.
* **`<leader>sh`**: Switch Source/Header — Instantly toggles between your `.cpp` source file and its corresponding `.h`/`.hpp` header file.

build, run & format (normal mode)
* **`<leader>r`**: Compile & Run — Saves the current file, compiles it using `g++` with the C++20 standard, and immediately runs the executable.
* **`<leader>fm`**: Format Code — Uses the language server (via clang-format) to instantly clean up and format your current file's indentation and layout.

diagnostics & history navigation (normal mode)
* **`]d`**: Next Diagnostic — Jumps your cursor forward to the next syntax error, warning, or hint in the file.
* **`[d`**: Previous Diagnostic — Jumps your cursor backward to the prior syntax error, warning, or hint in the file.
* **`<C-t>`**: Jump Back — Pops your location tag stack, returning your cursor to where it was before you used `gd` or `gD` to look up a definition.

