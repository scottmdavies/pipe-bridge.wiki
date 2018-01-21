+ process drawing in openCV Lambda function
  + remove symbols from drawing
  + draw contours
  + return contours dict {contour : list of points}

``` python

contours = {
    contour1 : [x1,y1,x2,y2,...xn,yn], 
    contour2 : [x1,y1,x2,y2,...xn,yn], 
    contour3 : [x1,y1,x2,y2,...xn,yn]
    } 

print(len(contours))
# 3
```