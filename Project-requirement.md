We want a new automated cleaning robot that can clean all surfaces in a house automatically without manual intervention.

To map the house, the robot will receive information about the room as a set of cells. Each cell represents:
• A cleanable space of 1 by 1 that can be occupied and cleaned (S).
• A column of 1 by 1 which can’t be occupied or cleaned (C)
• A wall (represented by an empty cell or by being outside the matrix) (null)
This map is provided as a matrix of m by n in which each element of the matrix is one of those items or else it is empty (null). For example, the 4x4 map (top left is always 0,0):