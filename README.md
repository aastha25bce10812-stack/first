# first
n = int(input("Enter number of elements: "))
arr = list(map(int, input("Enter the elements: ").split()))
k=int(input("Enter the value of k: "))
arr.sort()
k_smallest=arr[k-1]
print("the",k ,"th smallest number is",k_smallest)
