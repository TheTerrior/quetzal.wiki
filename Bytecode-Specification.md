#### OPCODES ####

UNUSED 00-0f

MEMORY 10-1f
1a - push_frame  #pushes a new frame to the stack
1b - pop_frame  #pops a frame from the stack


DEFINE VARIABLES 20-3f (push a new variable to the top stack frame)
20 - def_i8 [id: 32] [value: 8]
21 - def_i16 [id: 32] [value: 16]
22 - def_i32 [id: 32] [value: 32]
23 - def_i64 [id: 32] [value: 64]
24 - def_u8 [id: 32] [value: 8]
25 - def_u16 [id: 32] [value: 16]
26 - def_u32 [id: 32] [value: 32]
27 - def_u64 [id: 32] [value: 64]
28 - def_f32 [id: 32] [value: 32]
29 - def_f64 [id: 32] [value: 64]
2a - def_bool [id: 32] [value: 1]
2b - def_char [id: 32] [value: 8]
2c - def_rune [id: 32] [value: 32]


OPERATIONS 40-5f (perform operation on variables, push result to temp stack)
40 - add [id: 32] [id: 32]
41 - sub [id: 32] [id: 32]
42 - mult [id: 32] [id: 32]
43 - div [id: 32] [id: 32]
44 - mod [id: 32] [id: 32]
45 - exp [id: 32] [id: 32]
46 - neg [id: 32]
47 - abs [id: 32]
48 - log [id: 32] [id: 32]

4a - eq [id: 32] [id: 32]
4b - gt [id: 32] [id: 32]
4c - lt [id: 32] [id: 32]
4d - gte [id: 32] [id: 32]
4e - lte [id: 32] [id: 32]
4f - ne [id: 32] [id: 32]
50 - or [id: 32] [id: 32]
51 - and [id: 32] [id: 32]
52 - not [id: 32]

55 - b_and [id: 32] [id: 32]
56 - b_or [id: 32] [id: 32]
57 - b_xor [id: 32] [id: 32]
58 - b_not [id: 32]
59 - ls [id: 32] [id: 32]
5a - rs [id: 32] [id: 32]











DEPRECATED

OPERATIONS 40-5f
40 - add    [loc:2]{index:64}[loc:2]{index:64}
41 - sub    [loc:2]{index:64}[loc:2]{index:64}
42 - mult   [loc:2]{index:64}[loc:2]{index:64}
43 - div    [loc:2]{index:64}[loc:2]{index:64}
44 - mod    [loc:2]{index:64}[loc:2]{index:64}
45 - exp    [loc:2]{index:64}[loc:2]{index:64}
46 - neg    [loc:2]{index:64}
47 - incr   [loc:2]{index:64}
48 - decr   [loc:2]{index:64}

49 - eq     [loc:2]{index:64}[loc:2]{index:64}
4a - gt     [loc:2]{index:64}[loc:2]{index:64}
4b - lt     [loc:2]{index:64}[loc:2]{index:64}
4c - gte    [loc:2]{index:64}[loc:2]{index:64}
4d - lte    [loc:2]{index:64}[loc:2]{index:64}
4e - ne     [loc:2]{index:64}[loc:2]{index:64}
4f - or     [loc:2]{index:64}[loc:2]{index:64}
50 - and    [loc:2]{index:64}[loc:2]{index:64}
51 - not    [loc:2]{index:64}

52 - b_and  [loc:2]{index:64}[loc:2]{index:64}  #bitwise and
53 - b_or   [loc:2]{index:64}[loc:2]{index:64}
54 - b_xor  [loc:2]{index:64}[loc:2]{index:64}
55 - b_ls   [loc:2]{index:64}[loc:2]{index:64}
56 - b_rs   [loc:2]{index:64}[loc:2]{index:64}
57 - b_not  [loc:2]{index:64}

58 - is     [loc:2]{index:64}[loc:2]{index:64}

SPECIAL TYPES 60-6f
60 - call_func  [loc:2]{index:64}[loc:2]{index:64}  #function must receive a list
6f - end_block  [0]     #used to end a function and impl

LOOPS 70-7f
70 - loop   [name:64]                   #loops from here until end_loop until broken, should be followed with an add_scope
71 - while  [name:64][func_index:64]    #runs function every time, stops when broken or function returns false
72 - for    [name:64][start:64][end:64] #runs through all integer values from start (inclusive) to end (exclusive)

77 - end_loop   #ends the current loop, should be preceded by a rem_scope

78 - break                  #break the current loop
79 - break_name [name:64]   #given the name of the loop, break it




#### VARIABLE TYPES ####

00 - def_bool  
01 - def_char  
02 - def_f32   
03 - def_f64   
04 - def_i8    
05 - def_i16   
06 - def_i32   
07 - def_i64   
08 - def_u8    
09 - def_u16   
0a - def_u32   
0b - def_u64   

0c - def_array
0d - def_dict  
0e - def_list  
0f - def_set   
10 - def_string

11 - def_func  
12 - def_struct

19 - void   #used for function return type
1a - main   #used solely for the main function, returns a null 

1f - end    #used for ending a chain of types





#### MEMORY LOCATIONS ####

0 - local cache     #stored as vector, exclusive to the interpreter
1 - parameter array #supplied to a function
2 - heap            #mass storage