## Running the code:
```
make && ./philo arg1 arg2 arg3 arg4 arg5
```
>arg5 is optional

## New functions we are using

### [gettimeofday()](https://man7.org/linux/man-pages/man2/gettimeofday.2.html)
```
int	main(int argc, char *argv[])
{
	struct timeval current_time;

	gettimeofday(&current_time, NULL);
	printf("Seconds past from, 1/1/1970 : %ld\n", current_time.tv_sec);
	printf("Micro seconds we will add to the seconds : %ld\n", current_time.tv_usec);
}
```
-  tv_sec, is counting the seconds that have past from 1970, around  1634103844  <br />
-  tv_usec, is counting the rest microseconds, that we'll add to the seconds <br />
-  1 second = 1000000 microseconds

### [pthreads()](https://man7.org/linux/man-pages/man7/pthreads.7.html)
