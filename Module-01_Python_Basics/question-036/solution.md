def max_depth(lst):

    depth = 1

    for item in  lst:

       if isinstance(item, list):
           depth = max(depth, 1+max_depth(item))

    return depth

folders = [1, [2, [3,[1, [4,[9, 2], 4], 5], 6]]]

print("Maximum depth =  ", max_depth(folders))
