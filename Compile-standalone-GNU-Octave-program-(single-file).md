Basically, you need to download:

`sudo apt install liboctave-dev`

And then run the command:

`mkoctfile --link-stand-alone <main program file> -o <name of output exe>`

I would assume there is a makefile way of doing this as well.

to use Octave functions you have to init the interpreter. here is an example from the below link:

`#include <iostream>`
`#include <octave/oct.h>`
`#include <octave/octave.h>`
`#include <octave/parse.h>`
`#include <octave/interpreter.h>`

`int`
`main (void)`
`{`
  `string_vector argv (2);`
  `argv(0) = "embedded";`
  `argv(1) = "-q";`

  `octave_main (2, argv.c_str_vec (), 1);`

  `octave_idx_type n = 2;`
  `octave_value_list in;`

  `for (octave_idx_type i = 0; i < n; i++)`
    `in(i) = octave_value (5 * (i + 2));`

  `octave_value_list out = feval ("gcd", in, 1);`

  `if (out.length () > 0)`
    `std::cout << "GCD of ["`
              `<< in(0).int_value ()`
              `<< ", "`
              `<< in(1).int_value ()`
              `<< "] is " << out(0).int_value ()`
              `<< std::endl;`
  `else`
    `std::cout << "invalid\n";`

  `clean_up_and_exit (0);`
`}`

for more information, look [here](https://octave.org/doc/v4.2.2/Standalone-Programs.html).