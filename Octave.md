# Octave
Like Matlab but free

Basic arithmetic operations

```matlab
5+5  % ans =  10
3-2  % ans =  1
4*3  % ans =  12
1/3  % ans =  0.33333
2^4  % ans =  16
```

Logical operations

```matlab
1 == 2   % false ans = 0
1 ~= 2   % true  ans = 1
1 && 0   % and   ans = 0
1 || 0   % or    ans = 1
xor(1,0)
```

Change the prompt

```matlab
PS1('>> ' ); % changes prompt
a = 3;       % semicolon supresses output
```

Variables

```matlab
a = 3        %  a =  3
b = 'hello';
c = (3>=1);  %  c = 1
who          % shows the variables in the current scope
whos         % like who but with more details, sizes, bytes
clear a      % clears the a variable
clear        % without an argument clears all variables
```

Printing output

```matlab
a = pi  % a =  3.1416
a       % a =  3.1416
disp(a) % 3.1416
disp(sprintf('2 decimals: %0.2f', a)) % 2 decimals: 3.14
disp(sprintf('2 decimals: %0.6f', a)) % 2 decimals: 3.141593
format long
a   %  a =  3.14159265358979
format short
a   %  a =  3.1416
```

Matrices and vectors

```matlab
A = [1 2; 3 4; 5 6]
% A =
%
%    1   2
%    3   4
%    5   6

A = [1 2;
> 3 4;
> 5 6]
% A =
%
%    1   2
%    3   4
%    5   6

V = [1 2 3]
% V =
%
%   1   2   3

V = [1; 2; 3]
% V =
%
%   1
%   2
%   3

V = 1:0.1:2
% V =
%
% Columns 1 through 9:
%
%    1.0000    1.1000    1.2000    1.3000    1.4000    1.5000    1.6000    1.7000    1.8000
%
% Columns 10 and 11:
%
%    1.9000    2.0000

V = 1:6
% V =
%
%   1   2   3   4   5   6

ones(2,3)
% ans =
%
%   1   1   1
%   1   1   1

c = 2*ones(2,3)
% c =
%
%   2   2   2
%   2   2   2

w = ones(1,3)
% w =
%
%   1   1   1

w = zeros(1,3)
% w =
%
%   0   0   0

I = eye(4)
% I =
%
% Diagonal Matrix
%
%   1   0   0   0
%   0   1   0   0
%   0   0   1   0
%   0   0   0   1

A = [1 2; 3 4; 5 6]
% A =
%
%   1   2
%   3   4
%   5   6

size(A)
% ans =
%
%   3   2

size(A,1)  % ans =  3
size(A,2)  % ans =  2
v = [1 2 3 4]
% v =
%
%   1   2   3   4

length(v)    % ans =  4
length(A)    % size of the longest dimension %  ans =  3
length([1;2;3;4;5])                       %  ans = 5
s = v(1:2) % fist 2 elements of the vector
% s =
%
%   1
%   2

A = [1 2; 3 4; 5 6]
% A =
%
%   1   2
%   3   4
%   5   6

A(3,2)  %  ans =  6
A(2,:)  % ":" means every element along that row / column
% ans =
%
%   3   4

A(:,2)
% ans =
%
%   2
%   4
%   6

A([1 3], :)
% ans =
%
%   1   2
%   5   6

A(:,2) = [10; 11; 12]    % replaces the first column
% A =
%
%    1   10
%    3   11
%    5   12

A = [A, [100; 101; 102]]  % append another column vector to right
% A =
%
%     1    10   100
%     3    11   101
%     5    12   102

A(:)  % put all elements of A into a single vector
% ans =
%
%     1
%     3
%     5
%    10
%    11
%    12
%   100
%   101
%   102
```

```matlab
A = [1 2; 3 4; 5 6]
% A =
%
%   1   2
%   3   4
%   5   6

B = [11 12; 13 14; 15 16]
% B =
%
%   11   12
%   13   14
%   15   16

C = [A B]
% C =
%
%    1    2   11   12
%    3    4   13   14
%    5    6   15   16

C = [A; B]
% C =
%
%    1    2
%    3    4
%    5    6
%   11   12
%   13   14
%   15   16

C = [A; B]
% C =
%
%    1    2
%    3    4
%    5    6
%   11   12
%   13   14
%   15   16

size(C)
% ans =
%
%   6   2

[A B]   % same as [A, B]
% ans =
%
%    1    2   11   12
%    3    4   13   14
%    5    6   15   16
```

Random numbers

```matlab
w = rand(1,3)
% w =
%
%   0.929673   0.335081   0.071794

w = rand(3,3)
% w =
%
%   0.169280   0.861922   0.581426
%   0.811334   0.792225   0.879152
%   0.568244   0.019950   0.709208

w = randn(1,3)
% w =
%
%  -0.44849   1.36413  -0.48032
```

Getting help

```matlab
help rand
help hist
help help
```

Moving around

```matlab
pwd   %  ans = /scripts
ls
cd '/home/'
load featureX.dat
load('featureY.dat')
save hello.mat variable;
save hello.txt variable -ascii  % saves as a text file
```
