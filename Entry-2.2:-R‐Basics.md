Estimated: 3 hrs

Actual: 1 hr (skimmed thru R basics but havent typed stuff below)

## Chapters 1-4
Skipped these sections since I have R and RStudio installed and I'm familliar with its setup. The following chapters serve as a review for the upcoming quiz that is worth 20% of my mark.

## Chapter 5: Getting help for R
* `help(function_name)` or `?function_name`: used to retrieve documentaion for R functions, datasets, or other objects
  * If need help on operators, must place them in quotation marks e.g. `"+"`
* `??`: used to search for help files or functions containing a term. Similar to `healp.search()` but more concise
* `apropos()`: searches for objects such as functions, variables, or datasets matching the pattern provide. Note it is case-sensitive.

## Chapter 6: Basics of R Syntax

### Task 11
Gave the outputs to the following without using RStudio to test that my knowledge of these operators still remain.
```
5 
5 + 3 # return 8
5 + 1 / 2 # Think first: is this 3 or 5.5? Should be 5.5 following order of operations
3 * 2 + 1 # return 7
3 * (2 + 1) # return 9
2^3 # Exponentiation: return 8
8 ^ (1/3) # Third root via exponentiation: return 2
7 %% 2  # Modulo operation (remainder of integer division): return 1
7 %/% 2 # Integer division: return 3

# Logical operators return TRUE or FALSE
#    Unary:
TRUE
FALSE
! TRUE  # read carefully: the "!" (meaning "not") is easily overlooked: return not true so false
! FALSE # return not false so true
 
#    Binary operators
 
1 == 2 # return FALSE
1 != 2 # return TRUE
1 < 2 # return TRUE
1 > 2 # return FALSE
 
1 > 1 # return FALSE
1 >= 1 # return TRUE
1 < 1 # return FALSE
1 <= 1 # return TRUE
 
#    & (means AND)
TRUE & TRUE # return TRUE
TRUE & FALSE # return FALSE
FALSE & FALSE # return FALSE
 
#    | (means OR)
TRUE | TRUE # return TRUE
TRUE | FALSE # return TRUE
FALSE | FALSE # return FALSE
 
# Predict what this will return
!(FALSE | (! FALSE)) # return FALSE
```

### Values of Variables
I didn't know that variables can be printed in three different ways. I always just knew the first two.
```
numbers <- sample(1:20, 5)

# 1. Use print statements
print(numbers)

# 2. Just call the variable name
numbers

# 3. Encase the entire expression in parenthesis
(numbers <- sample(1:20, 5))
```

### Task 12
Write R expressions for the following:

1. To check whether lastNum is less than 6 or greater than 10 
`lastNum < 6 | lastNum > 10`

2. To check whether lastNum is in the interval [10, 20)
`lastNum %in% seq(10, 20)`
Alternative solution from text: `lastNum >= 10 & lastNum < 20`

3. To output TRUE if the following operation gives 2
    * take lastNum
    * divide it by 7
    * subtract the integer part and the first digit after the decimal point (hint: multiply by 10, then integer division by 1 gives you ... what)
    * multiply by 100
    * integer divide by 1
    * take the third root
`(((((lastNum / 7) - floor((lastNum/7)*10)/10)*100) %/%1)^(1/3))==2`
Alternative solution from text: `((((9/7) - ((((9/7) * 10) %/% 1 )/10)) * 100) %/% 1 )^(1/3) == 2`

## Chapter 7: R scalars and vectors

## Chapter 8: Dataframes
* Always add the argument `stringsAsFactors = FALSE` when creating dataframes because if this is TRUE, R will convert all strings in the input to factors which may cause problems.
* `rownames(df) <- some_vec` to rename the row names. Also `colnames` for columns
* `nrow(df), ncol(df)` to get the dimensions of the dataframe
* `df$x, df["x", ] to retrieve a row
* `df[, 1], df[, "y"] to retrieve a column
* `rbind(df, df_row)` to append a row formatted as a dataframe
