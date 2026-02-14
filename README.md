Norm of a matrix


Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.

Equipment’s required:
Hardware – PCs
Anaconda – Python 3.7 Installation / Moodle-Code Runner


Algorithm:
1. Get the input matrix using np.array()   
2. Find the 2-norm of the matrix using np.linalg.norm()
3. Print the norm of the matrix in two decimal places.


Program:
# 1-Norm of a Matrix
```
'''
Program to find the 1-Norm of a matrix and display the results in two decimal places.
Developed by : BHAVITRA B
Register number: 212225040047
'''
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,1)
norm_of_mat="{:.2f}".format(ans)
print(norm_of_mat)
```


# 2-Norm of a Matrix
```
'''
Program to find 2-norm of a matrix.
Developed by: BHAVITRA B
RegisterNumber: 212225040047
'''
import numpy as np
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,2)
norm_of_mat="{:.2f}".format(ans)
print(norm_of_mat)
```


# Infinity Norm of a Matrix
```
'''
Program to find Infinity norm of a matrix.
Developed by: BHAVITRA B
RegisterNumber: 212225040047
'''
import numpy as np
mat=np.array(eval(input()))

norm=np.linalg.norm(mat,ord=np.inf)
print("{:.2f}".format(norm))
```

Output:
1-Norm of a Matrix
<img width="1225" height="236" alt="image" src="https://github.com/user-attachments/assets/801a11d6-8f4f-4043-90aa-b1be0a082c6e" />




2-Norm of a Matrix
<img width="1220" height="277" alt="image" src="https://github.com/user-attachments/assets/603c8568-930b-418f-90bf-fdb3d3eb55da" />




Infinity Norm of a Matrix
<img width="1210" height="227" alt="image" src="https://github.com/user-attachments/assets/2f9fd17e-039b-47ad-a591-708a6a37f316" />




Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
