This command designed to get combinations for specifyied list of keywords. You can define delimiter to split words in combination, add suffix and prefix to each combination, determine count of the words of which consist a combination.

## Help
To see the usage: `PasswordListGenerator.exe comb`

If you want to see additional help: `PasswordListGenerator.exe help comb`

## Options
There are few options for tuning combination module for your purposes.

### Input file
The option `-i` or `--in-file` is required option. It's mean, the combination module will not start until this option is not specifyied. Input file must contains keywords one per line. Keywords can contains any utf-8 (or [another coding](#specify-encoding)) symbols.  
It's only one possible method to provide list of keywords in the program: specifying file use `-i` or `--in-file` options.

`PasswordListGenerator.exe comb -i input_file.txt`

Also you can see demonstration examples in [demo folder](https://github.com/gek0n/passwordlistgenerator/tree/master/PasswordListGenerator/demo/combinations_demo).

### Change output
There are two ways to get output substitutions from the program:
* [Specify output file as option](#specify-output-file-as-option)
* [Redirect output to file](#redirect-output-to-file)

Also you can see demonstration examples in [demo folder](https://github.com/gek0n/passwordlistgenerator/tree/master/PasswordListGenerator/demo/combinations_demo).

#### Specify output file as option
If you want get output combinations in file, you can specify filename by using `-o` or `--out-file`.

`PasswordListGenerator.exe comb -i input_file.txt -o output_file.txt`

After the program is executed, all combinations can de found in `output_filename.txt`.

#### Redirect output to file
You can also just redirect program output into any file by console command > or >>.

`PasswordListGenerator.exe comb -i input_file.txt >> output_filename`

After the program is executed, all combinations can de found in `output_filename.txt`.

### Repetitions
Every combination of source words can consist of [max number elements](#change-maximum-length-of-elements). By default all combinations does not contain repeated words. But you can specify `-r` or `--repetition` option to allow program compute combinations with repetitions.

`PasswordListGenerator.exe comb -i input_file.txt -r`

### Change maximum length of elements
When program is start, it get list of source words from input file and compute all possible combinations from those words. Every combinations consist of so many words that we specifyied in `-m` or `--max-length` option. By default value of `--max-length` option is 2, but you can specifyied it between **2** and **10**.

`PasswordListGenerator.exe comb -i input_file.txt -m 8`

If you provide input file with number of words less, than you specifyied in `--max-length` option, then you need turn on `--repetition` option. In otherwise error will be appeared on the screen.

### Affixes and delimiter
Every combination consist of `[PREFIX]` in the beginning of the combination, `[SUFFIX]` in the ending of combination, and `[DELIMITER]` between every word in combination. By default `[PREFIX]` and `[SUFFIX]` are empty strings, and `[DELIMITER]` is `" "` (space symbol).  
You can specify this parameters by using `--prefix`, `--suffix` and `--delimiter` respectively.

`PasswordListGenerator.exe comb -i input_file.txt --delimiter a --prefix 1 --suffix AQUA`

If you want to use not alphanumeric symbols as delimiter, then you better should use "" (double quotes) to specify the symbols.

`PasswordListGenerator.exe comb -i input_file.txt --delimiter="|" --prefix="1998_<>?!:"`

### Specify encoding
If you want input file in some not `UTF-8` encoding, you need to specify `--in-encoding` option (or `--out-encoding` for output combinations). You can specify any encoding in this option:

`PasswordListGenerator.exe comb --in-encoding="cp1251" -i input_file`

Default encoding for input and output is `UTF-8`. Also, you can find list of available encodings on [.NET System.Text.Encoding documentation](https://msdn.microsoft.com/ru-ru/library/system.text.encoding(v=vs.110).aspx).

### Verbose
If you want to see more information about combinations, you must specify `-v` or `--verbose` option.