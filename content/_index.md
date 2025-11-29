# Simple 1 {test=simple}

# Simple 1 
{test=simple}

# Slice 1 {test=[1, 2, 3]}

# Slice 1 
{test=[1, 2, 3]}

# Slice 2 {test=[1, 2, string]}

# Slice 2 
{test=[1, 2, string]}

# Nested 1 {test={a=1}}

# Nested 1 
.{test={a=1}} -- panic

# Nested 2 {test=[a, simple, "attribute", { with="nested values" }]}

# Nested 2 
.{test=[a, simple, "attribute", { with="nested values" }]} -- panic
