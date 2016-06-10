# Welcome to the file-operations wiki!

## What is this project about?

This is a C program that reads data contains height, weight and ID numbers of group of people lives in a region of city ‘A’ from source file (as input) and calculates Body Mass Index. The program calculates absolute difference between BMI and the given threshold value, then sort people by that calculated difference. Only ‘M’ people can get treatment, therefore program prints first ‘M’ highest difference valued people of the sorted listed into output file.

The program can get total number of people (N), number of people whose BMI value are the farthest from the threshold and threshold value while executing. If user does not pass these arguments, program will use default values for these variables. Program first opens input ant output file (if there is not output file, it will create it) reads the data in the input file, then calculates BMI values for each person in the file. Program calculates absolute difference between BMI and threshold value. When calculations are done, program sorts people by BMI value differences in decreasing order and first M people will be written in the output file with their IDs, heights, weights and BMI differences. After all these steps program says goodbye.

The equation for BMI calculation is:

       BMI = mass(kg) / (height(m)^2)

Hence total number of people (N) is variable, program uses dynamic memory allocation. Program allocates just enough memory to store N people for struct pointer. When all process is done, program frees the memory used by the struct pointer.

The program handles cases such as input file is unable to be opened. If there is not such input file “height_weight.txt”, it terminates with an error message. Another case that program must handle is to check if user passed arguments while executing or not. If user does not pass arguments, program uses default values for process. The other case program handles is unit conflicts while BMI calculation. In the input file heights values are in the centimeter unit while BMI must be calculated with height value in meter unit. To solve this problem, program converts height values to meter unit for every person.

**Ugurcan Polat**


