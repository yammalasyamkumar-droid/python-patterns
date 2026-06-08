              5*5 stars printing
rows = 5

for i in range(rows):
    res = ""
    for j in range(rows):
        res += "* "
    print(res)

                       right angle triangle
rows = 5
for row in range(rows):
    res = " "
    for col in range(row + 1):
        res += "* "
    print(res)

                        inverted right angle triangle
rows = 5
for row in range(1, rows + 1):
    res = " "
    for col in range(row):
        res += str(row) + " "
    print(res)

           number pattern
rows=5
for i in range(1,rows+1):
    res=""
    for j in range(1,i+1):
        res+=str(j)+" "
    print(res)
                      #square pattern
rows=5
for i in range(1,rows+1):
    res=""
    for j in range(1,rows+1):
        if i==1 or i==5 or j==1 or j==5:
            res+="* "
        else:
            res+=" "+ " "
    print(res)

                 diamond pattern
rows=5
for i in range(1,rows+1):
    res=""
    for j in range(1,rows+1):
        if i==j or i+j==rows+1:
            res+="* "+" "
        else:
            res+=" "+ " "
    print(res)


                     #1 
                     #2 3
                       4 5 6
                       7 8 9 10
 rows=4
n=1

for i in range(1,rows+1):
    res=""
    for j in range(1,i+1):
        res+=str(n)+" "
        n+=1
    print(res)
                    ##triangle
rows=6
for i in range(1,rows+1):
    res=""
    for space in range(rows-i):
        res+=" "
    for j in range(1,i+1):
        res+="*"+" "
    print(res)


                #left triangle
rows=6
for i in range(1,rows+1):
    res=""
    for space in range(rows-i):
        res+=" " + " "
    for j in range(1,i+1):
        res+="*"+" "
    print(res)

##########print E using ***'s
rows=5
mid=rows//2+1
for i in range(1,rows+1):
    res=""
    for j in range(1,rows+1):
        if i==1 or i==mid or i==rows or j==1:
            res+="*"+" "
        else:
            res+=" "+" "
    print(res)

#######printing H
rows=5
mid=rows//2+1
for i in range(1,rows+1):
    res=""
    for j in range(1,rows+1):
        if i==mid or j==1 or j==rows:
            res+="*"+" "
        else:
            res+=" "+" "
    print(res)


## printing N using **
rows=5
for i in range(1,rows+1):
    res=""
    for j in range(1,rows+1):
        if i==j or j==rows or j==1:
            res+="*"+" "
        else:
            res+=" "+" "
    print(res)


         ### print Z using ***'s
rows=5
for i in range(1,rows+1):
    res=""
    for j in range(1,rows+1):
        if i==1 or i==rows or i+j==rows+1:
            res+="*"+" "
        else:
            res+=" "+" "
    print(res)


## printing s using ***'s

rows=5
mid=rows//2+1
for i in range(1,rows+1):
    res=""
    for j in range(1,rows+1):
        if i==1 or i==mid or i==rows or (j==1 and i<mid) or (j==rows and i>mid):
            res+="*"+" "
        else:
            res+=" "+" "
    print(res)

##print F using ***'s
rows=5
mid=rows//2+1
for i in range(1,rows+1):
    res=""
    for j in range(1,rows+1):
        if i==1 or i==mid or j==1:
            res+="*"+" "
        else:
            res+=" "+" "
    print(res)


############## print B using ***'s
rows=5
mid=rows//2+1
for i in range(1,rows+1):
    res=""
    for j in range(1,rows+1):
        if i==1 or i==mid or i==rows or j==1 or j==rows:
            res+="*"+" "
        else:
            res+=" "+" "
    print(res)
