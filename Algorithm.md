### quick sort
```go
func quickSort(arr []int, left int, right int) {

	i := left
	j := right

	tmp := 0
	pivot := arr[(left+right)/2]
	pivotf := math.Abs(float64(pivot))

	for i <= j {
		for math.Abs(float64(arr[i])) < pivotf {
			i++
		}
		for math.Abs(float64(arr[j])) > pivotf {
			j--
		}

		if i <= j {
			tmp = arr[i]
			arr[i] = arr[j]
			arr[j] = tmp
			i++
			j--
		}
	}

	if left < j {
		quickSort(arr, left, j)
	}
	if i < right {
		quickSort(arr, i, right)
	}
}
```