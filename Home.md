Welcome to the casualhdl-compiler wiki!

Steps

####Tokenizer

The first step of compiling a casual hdl file is to tokenize it.

The tokenizer produces a dictionary that represents the chdl file.  It defines the following parts:

- libraries
- entity
- ports
    - clocks
    - resets
    - signals
        - name
        - type
        - left
        - right
- vars
    - name
    - type
    - left
    - right
- procedures
    - name
    - procedure type
    - reset
    - clock
    - lines ( content )
        - line number
        - line

This input ...

#
    # entity: counter32
    # description: basic 32 bit counter with reset and done pulse
    # author: Timothy Duffy ( tim@timduffy.me )
    #

    library chdl.basic
    entity counter32

    port clk = clock()
    port reset = reset()    
    port reset_count = bit()
    port max = vector(31, 0)
    port done = bit()
    #port reset_counter = vector(31, 0)

    #var reset_count_reg = bit()
    var count = vector(31, 0)

    proc counter_decode = sync(clk, reset):
        reset:
            count = zeros

        if reset_count = 1:
            count = zeros
        elsif count = count_max:
            done = 1
        else:
            count++

... produces this output ...

    {
        "library": "chdl.basic", 
        "entity": "counter32", 
        "components": [], 
        "ports": {
            "signals": [
                {
                    "type": "std_logic", 
                    "name": "reset_count"
                }, 
                {
                    "right": "0", 
                    "type": "std_logic_vector", 
                    "name": "max", 
                    "left": "31"
                }, 
                {
                    "type": "std_logic", 
                    "name": "done"
                }
            ], 
            "resets": [
                "reset"
            ], 
            "clocks": [
                "clk"
            ]
        },
        "vars": [
            {
                "name": "count", 
                "type": "std_logic_vector", 
                "left": "31",
                "right": "0" 
            }
        ], 
        "procedures": [
            {
                "name": "counter_decode", 
                "proc_type": "sync", 
                "clock": "clk"
                "reset": "reset", 
                "lines": [
                    {
                        "line_number": 20, 
                        "line": "    reset:"
                    }, 
                    {
                        "line_number": 21, 
                        "line": "        count = zeros"
                    }, 
                    {
                        "line_number": 23, 
                        "line": "    if reset_count = 1:"
                    }, 
                    {
                        "line_number": 24, 
                        "line": "        count = zeros"
                    }, 
                    {
                        "line_number": 25, 
                        "line": "    elsif count = count_max:"
                    }, 
                    {
                        "line_number": 26, 
                        "line": "        done = 1"
                    }, 
                    {
                        "line_number": 27, 
                        "line": "    else:"
                    }, 
                    {
                        "line_number": 28, 
                        "line": "        count++"
                    }
                ]
            }
        ]
    }