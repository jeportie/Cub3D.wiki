### Understanding Matrices in Mathematics and Programming (C Implementation)

Matrices are powerful mathematical tools for representing and performing linear transformations, such as scaling, rotating, and projecting points in space. They are widely used in computer graphics, physics simulations, and AI.

---

## 1. **Understanding Matrices in Math**

A **matrix** is a rectangular array of numbers organized into rows and columns. For a 3D transformation, we typically use **4x4 matrices** in homogeneous coordinates to account for translation, rotation, scaling, and perspective projection.

### Matrix Basics
- A matrix transforms a **vector** by multiplication:
  
![Screenshot from 2024-11-28 10-46-24](https://github.com/user-attachments/assets/cae54116-addb-40e9-8fb9-a31a0191e319)

Example:

![Screenshot from 2024-11-28 10-47-26](https://github.com/user-attachments/assets/caca9fb1-bf66-479b-92c1-2d2ceb638b6c)

This is the **identity matrix**, which doesn’t change the vector.

### Homogeneous Coordinates:
To include translations (shifting positions in space), we add a fourth dimension \(w\):

![Screenshot from 2024-11-28 10-48-17](https://github.com/user-attachments/assets/278cf753-4b32-4501-877f-d1a9f73e1d27)

A **4x4 matrix** is then used to perform combined transformations, including perspective.

---

## 2. **Level 1: Simple Perspective Transformation Matrix**

The perspective projection maps 3D points to 2D points with depth. Here's a simple perspective matrix:

![Screenshot from 2024-11-28 10-49-28](https://github.com/user-attachments/assets/64d1e860-9b97-4b68-8c40-eff76a1906f1)

### C Implementation

```c
#include <stdio.h>

// Function to multiply a 4x4 matrix with a 4D vector
void multiply_matrix_vector(float mat[4][4], float vec[4], float result[4]) {
    for (int i = 0; i < 4; i++) {
        result[i] = 0;
        for (int j = 0; j < 4; j++) {
            result[i] += mat[i][j] * vec[j];
        }
    }
}

// Main function demonstrating perspective projection
int main() {
    // Simple perspective matrix with focal length d = 2.0
    float perspective[4][4] = {
        {1, 0, 0, 0},
        {0, 1, 0, 0},
        {0, 0, 1, -1.0 / 2.0}, // d = 2.0
        {0, 0, 1, 0}
    };

    // A 3D point in homogeneous coordinates
    float point[4] = {3, 4, 5, 1}; // (x, y, z, w)
    float result[4];

    // Apply the matrix
    multiply_matrix_vector(perspective, point, result);

    // Normalize by w
    for (int i = 0; i < 3; i++) {
        result[i] /= result[3];
    }

    printf("Projected Point: (%.2f, %.2f, %.2f)\n", result[0], result[1], result[2]);
    return 0;
}
```

### Output
For a point \((3, 4, 5)\) with \(d = 2.0\), you get:
```
Projected Point: (1.50, 2.00, 1.67)
```

---

## 3. **Level 2: OpenGL-Like Perspective Matrix**

An OpenGL perspective matrix includes **field of view (FOV)**, **aspect ratio**, **near plane**, and **far plane**:

![Screenshot from 2024-11-28 10-50-30](https://github.com/user-attachments/assets/1789cca7-5e6b-459f-ae9e-fa2b941cf52a)

### C Implementation

```c
#include <math.h>
#include <stdio.h>

void compute_perspective_matrix(float fov, float aspect, float near, float far, float mat[4][4]) {
    float tan_half_fov = tan(fov / 2.0f);
    mat[0][0] = 1.0f / (aspect * tan_half_fov);
    mat[1][1] = 1.0f / tan_half_fov;
    mat[2][2] = -(far + near) / (far - near);
    mat[2][3] = -1.0f;
    mat[3][2] = -(2.0f * far * near) / (far - near);
    mat[3][3] = 0.0f;
}

// Example usage
int main() {
    float perspective[4][4] = {0};
    float fov = 90.0f * M_PI / 180.0f; // Convert degrees to radians
    float aspect = 16.0f / 9.0f;       // Aspect ratio
    float near = 0.1f;
    float far = 100.0f;

    compute_perspective_matrix(fov, aspect, near, far, perspective);

    printf("OpenGL-like Perspective Matrix:\n");
    for (int i = 0; i < 4; i++) {
        for (int j = 0; j < 4; j++) {
            printf("%.2f ", perspective[i][j]);
        }
        printf("\n");
    }
    return 0;
}
```

---

## 4. **Level 3: Unreal Blueprint Node in C**

In Unreal Engine, a blueprint node acts as a **function or operation** in a graph. For a matrix operation node:

### Simulating an Unreal Blueprint Node in C
```c
#include <stdio.h>
#include <math.h>

// Function to multiply two 4x4 matrices
void multiply_matrices(float a[4][4], float b[4][4], float result[4][4]) {
    for (int i = 0; i < 4; i++) {
        for (int j = 0; j < 4; j++) {
            result[i][j] = 0;
            for (int k = 0; k < 4; k++) {
                result[i][j] += a[i][k] * b[k][j];
            }
        }
    }
}

// Perspective matrix generator (like a Blueprint Node)
void perspective_blueprint_node(float fov, float aspect, float near, float far, float mat[4][4]) {
    compute_perspective_matrix(fov, aspect, near, far, mat);
}

// Example: Combining rotation and perspective in a "node-like" way
int main() {
    // Perspective matrix
    float perspective[4][4] = {0};
    perspective_blueprint_node(90.0f * M_PI / 180.0f, 16.0f / 9.0f, 0.1f, 100.0f, perspective);

    // Rotation matrix (example for 45 degrees around Z-axis)
    float rotation[4][4] = {
        {cos(M_PI / 4), -sin(M_PI / 4), 0, 0},
        {sin(M_PI / 4), cos(M_PI / 4), 0, 0},
        {0, 0, 1, 0},
        {0, 0, 0, 1}
    };

    // Combined matrix
    float combined[4][4] = {0};
    multiply_matrices(perspective, rotation, combined);

    printf("Combined Perspective + Rotation Matrix:\n");
    for (int i = 0; i < 4; i++) {
        for (int j = 0; j < 4; j++) {
            printf("%.2f ", combined[i][j]);
        }
        printf("\n");
    }
    return 0;
}
```

---

## Summary

1. **Simple Perspective**: Teaches the core concept of dividing by depth.
2. **OpenGL Perspective**: Adds complexity with FOV, aspect ratio, near, and far planes.
3. **Unreal-like Node**: Combines multiple transformations (e.g., perspective + rotation) into reusable building blocks.

This progression mirrors how computer graphics evolve from simple to advanced systems, enabling you to scale your understanding systematically.