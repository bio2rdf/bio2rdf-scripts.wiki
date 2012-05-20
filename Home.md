Welcome to the bio2rdf-scripts wiki!



{background:#ddd}. |_. Item |_. Status |_. Comments |
|<. Import basic libraries from SmartEiffel & ESE |=. *{color:green}DONE* |<. From SmartEiffel we need io, storage, kernel, strings... From ESE we need the parser. |
|<. Clean libraries licenses |=. *{color:red}TODO* |<. |
|<. Build the basic parser and AST structure  |=. *{color:green}DONE* |<. AST written using ESE's parser library. |
|<. Build the semantics structure  |=. *{color:green}DONE* |<. Well, mainly. Initialize and check all the types of the system using the AST. Agents are still buggy. |
|<. Build an interpreter  |=. *{color:orange}ONGOING* |<. Run the program directly using the semantics structures. useful to debug the semantics structures, and also as preparatory work for both the REPL and the compiler. And of course, very useful in its own right. |
|<. Generate LLVM code using the LLVM backend |=. *{color:red}TODO* |<. Will use the above semantics structure and visitors |
|<. "REPL":http://en.wikipedia.org/wiki/Read-eval-print_loop |=. *{color:orange}ONGOING* |<. Will be based on a "interpreter+debugger" simple combination. |
|<. Build the LLVM backend |=. *{color:orange}ONGOING* |<. Started writing wrappers for the C binding. Investigating whenever current SE allows for direct usage of C++ API |
|<. Bootstrap from SmartEiffel |=. *{color:red}TODO* |<. When all of the above is done. |
