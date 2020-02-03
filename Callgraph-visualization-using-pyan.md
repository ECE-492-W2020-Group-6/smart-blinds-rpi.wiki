# Install pyan

`pip install git+https://github.com/ttylec/pyan`

# Create callgraph

This command finds all python files (except unit tests) and creates a call graph for them. Doesn't work 100% (it can't parse enums for example) but it looks okay enough.

`pyan $(find .  -path ./tests -prune -o -name "*.py" -print) --dot --colored --no-defines --grouped | dot -Tpng -Granksep=1.5 -o graph.png`

