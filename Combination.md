This command designed to get combinations for specifyied list of keywords. You can define delimiter to split words in combination, add suffix and prefix to each combination, determine count of the words of which consist a combination.

##Help
To see the usage: `PasswordListGenerator.exe comb`

If you want to see additional help: `PasswordListGenerator.exe help comb`

##Options
There are few options for tuning combination module for your purposes.

###Input file
The option `-i` or `--in-file` is required option. It's mean, the combination module will not start until this option is not specifyied.  
Input file must contains keywords one per line. Keywords can contains any utf-8 (or [another coding](#specify-encoding)) symbols.  
It's only one possible method to provide list of keywords in the program: specifying file use `-i` or `--in-file` options.

`PasswordListGenerator.exe comb -i input_file.txt`

Also you can see demonstration examples in [demo folder](https://github.com/gek0n/passwordlistgenerator/tree/dev/PasswordListGenerator/demo/combinations_demo).

###Change output
There are two ways to get output substitutions from the program:
* [Specify output file as option](#specify-output-file-as-option)
* [Redirect output to file](#redirect-output-to-file)

Also you can see demonstration examples in [demo folder](https://github.com/gek0n/passwordlistgenerator/tree/dev/PasswordListGenerator/demo/combinations_demo).

####Specify output file as option
If you want get output combinations in file, you can specify filename by using `-o` or `--out-file`.

`PasswordListGenerator.exe comb -i input_file.txt -o output_file.txt`

After the program is executed, all combinations can de found in `output_filename.txt`.

####Redirect output to file
You can also just redirect program output into any file by console command > or >>.

`PasswordListGenerator.exe comb -i input_file.txt >> output_filename`

After the program is executed, all combinations can de found in `output_filename.txt`.

###Repetitions


###Change maximum length of elements

###Affixes and delimiter

###Specify encoding
If you want input file in some not `UTF-8` encoding, you need to specify `--in-encoding` option (or `--out-encoding` for output combinations). You can specify any encoding in this option:

`PasswordListGenerator.exe comb --in-encoding="cp1251" -i input_file`

Default encoding for input and output is `UTF-8`. Also, you can find list of available encodings on [.NET System.Text.Encoding documentation](https://msdn.microsoft.com/ru-ru/library/system.text.encoding(v=vs.110).aspx).

###Verbose