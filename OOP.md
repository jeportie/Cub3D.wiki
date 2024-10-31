Below is a roadmap and detailed plan for creating an Object-Oriented Programming (OOP) library in C, tailored to your project goals at 42 School Paris. This OOP library aims to introduce class-like structures and task management in C, facilitating the retro-engineering of C++ blueprints within the constraints of the 42 school norms.

---

## **Roadmap for Developing the OOP C Library**

### **Phase 1: Foundation Setup**

1. **Understand OOP Concepts in C**
   - **Objective**: Grasp how OOP principles (encapsulation, inheritance, polymorphism) can be implemented in C.
   - **Action**: Study struct-based designs, function pointers, and encapsulation techniques in C.

2. **Define Coding Standards**
   - **Objective**: Ensure compliance with 42 school norms.
   - **Action**: Review the 42 school's coding guidelines to align the library's design and implementation.

3. **Design the Core Architecture**
   - **Objective**: Plan the library's structure, focusing on modularity and reusability.
   - **Action**: Create UML diagrams to map out classes (as structs), methods, and relationships.

### **Phase 2: Implement Core OOP Features**

1. **Create Base Class Structures**
   - **Objective**: Implement structs that represent classes with associated methods.
   - **Action**: Define structs with data members and function pointers for methods.

2. **Encapsulation Mechanisms**
   - **Objective**: Hide internal data and provide access through functions.
   - **Action**: Use static variables and provide getter/setter functions.

3. **Inheritance Simulation**
   - **Objective**: Allow structs to inherit properties and methods from other structs.
   - **Action**: Embed parent structs within child structs to simulate inheritance.

4. **Polymorphism Implementation**
   - **Objective**: Enable functions to operate on different data types through a common interface.
   - **Action**: Use function pointers and void pointers to achieve runtime polymorphism.

### **Phase 3: Advanced Features and Optimization**

1. **Memory Management**
   - **Objective**: Handle dynamic memory allocation and deallocation safely.
   - **Action**: Implement constructor and destructor functions for each "class."

2. **Task and Event System**
   - **Objective**: Introduce task management to handle asynchronous operations.
   - **Action**: Design a task scheduler that can queue and execute tasks/events.

3. **Integration with MinilibX**
   - **Objective**: Enhance MinilibX with additional functionality using the OOP library.
   - **Action**: Wrap MinilibX functions within classes/structs for easier management.

4. **Error Handling Mechanisms**
   - **Objective**: Provide robust error detection and reporting.
   - **Action**: Implement a standardized error handling system across the library.

### **Phase 4: Testing and Documentation**

1. **Unit Testing**
   - **Objective**: Validate each component of the library individually.
   - **Action**: Write test cases for each class and function using a testing framework.

2. **Integration Testing**
   - **Objective**: Ensure that all parts of the library work together seamlessly.
   - **Action**: Test the library within the context of the FPS game project.

3. **Documentation**
   - **Objective**: Provide comprehensive documentation for users and contributors.
   - **Action**: Write detailed comments, usage examples, and a developer's guide.

---

## **Detailed Plan for the OOP Library**

### **1. Class Representation in C**

- **Structs as Classes**: Use `struct` to represent classes, encapsulating data members.
  
  ```c
  typedef struct s_player {
      int x;
      int y;
      void (*move)(struct s_player *, int, int);
  } Player;
  ```

- **Methods as Function Pointers**: Include function pointers within structs to represent methods.

### **2. Encapsulation**

- **Private Data Members**: Use `static` variables in the implementation file to restrict access.

- **Accessors and Mutators**: Provide `get` and `set` functions to manipulate private data.

  ```c
  int get_x(Player *self) {
      return self->x;
  }

  void set_x(Player *self, int x) {
      self->x = x;
  }
  ```

### **3. Inheritance**

- **Struct Embedding**: Include a base struct within a derived struct to simulate inheritance.

  ```c
  typedef struct s_entity {
      int id;
      void (*update)(struct s_entity *);
  } Entity;

  typedef struct s_enemy {
      Entity base;
      int health;
  } Enemy;
  ```

- **Method Overriding**: Assign different functions to function pointers in derived structs.

### **4. Polymorphism**

- **Function Pointers with Common Signatures**: Use function pointers to point to different implementations.

  ```c
  void update_entity(Entity *self) {
      // Default update behavior
  }

  void update_enemy(Entity *self) {
      // Enemy-specific update behavior
  }

  // Assign appropriate update functions
  entity->update = update_entity;
  enemy->base.update = update_enemy;
  ```

### **5. Constructors and Destructors**

- **Initialization Functions**: Provide functions to initialize and clean up structs.

  ```c
  Player *new_player(int x, int y) {
      Player *player = malloc(sizeof(Player));
      player->x = x;
      player->y = y;
      player->move = &player_move;
      return player;
  }

  void delete_player(Player *player) {
      free(player);
  }
  ```

### **6. Task Management System**

- **Task Struct**: Define a struct to represent a task with a function pointer and context.

  ```c
  typedef struct s_task {
      void (*execute)(void *);
      void *context;
      struct s_task *next;
  } Task;
  ```

- **Task Scheduler**: Implement a queue to manage and execute tasks.

  ```c
  void schedule_task(Task **head, Task *new_task) {
      // Add task to the queue
  }

  void execute_tasks(Task **head) {
      // Execute all tasks in the queue
  }
  ```

### **7. Enhancing MinilibX**

- **Wrapper Functions**: Create higher-level functions that wrap MinilibX calls.

  ```c
  typedef struct s_window {
      void *mlx_ptr;
      void *win_ptr;
      int width;
      int height;
  } Window;

  Window *create_window(int width, int height, char *title) {
      // Initialize mlx and create window
  }
  ```

- **Event Handling**: Use the task system to manage MinilibX events asynchronously.

### **8. Error Handling**

- **Error Codes and Messages**: Define standard error codes and messages.

  ```c
  typedef enum e_error {
      ERR_NONE,
      ERR_MEMORY,
      ERR_INVALID_INPUT,
      // Add more as needed
  } ErrorCode;

  const char *error_messages[] = {
      "No error",
      "Memory allocation failed",
      "Invalid input provided",
      // Add more as needed
  };
  ```

- **Error Reporting Functions**: Provide functions to report and handle errors.

  ```c
  void report_error(ErrorCode code) {
      fprintf(stderr, "Error: %s\n", error_messages[code]);
  }
  ```

### **9. Documentation and Usage**

- **Header Files**: Organize public interfaces in header files with clear comments.

- **Inline Documentation**: Use comments to explain complex logic and usage.

- **Examples**: Provide example programs demonstrating how to use the library.

---

## **Applying the OOP Library to the FPS Game Project**

### **Core Game Components**

- **Map Class**: Represents the game map with methods to load, render, and update.

  ```c
  typedef struct s_map {
      int width;
      int height;
      int **data;
      void (*load)(struct s_map *, const char *filename);
      void (*render)(struct s_map *, Window *window);
  } Map;
  ```

- **Player Class**: Manages player state and behaviors.

  ```c
  typedef struct s_player {
      int x;
      int y;
      float angle;
      void (*move)(struct s_player *, int direction);
      void (*rotate)(struct s_player *, float angle);
  } Player;
  ```

### **Rendering System**

- **RayCasting Class**: Handles the ray-casting logic for rendering the 3D perspective.

  ```c
  typedef struct s_raycaster {
      void (*cast_rays)(struct s_raycaster *, Map *map, Player *player, Window *window);
  } RayCaster;
  ```

- **Texture Class**: Manages texture loading and mapping.

  ```c
  typedef struct s_texture {
      int width;
      int height;
      int *pixels;
      void (*load)(struct s_texture *, const char *filename);
  } Texture;
  ```

### **Entities and Objects**

- **Enemy Class**: Inherits from a generic Entity class and adds enemy-specific behavior.

  ```c
  typedef struct s_entity {
      int x;
      int y;
      void (*update)(struct s_entity *);
  } Entity;

  typedef struct s_enemy {
      Entity base;
      int health;
      void (*attack)(struct s_enemy *, Player *player);
  } Enemy;
  ```

### **Task System Integration**

- **Event Handling**: Use tasks to manage input events and game updates.

  ```c
  void handle_input(void *context) {
      // Process input events
  }

  void update_game_state(void *context) {
      // Update game logic
  }

  // Schedule tasks
  Task *input_task = create_task(&handle_input, context);
  Task *update_task = create_task(&update_game_state, context);
  schedule_task(&task_queue, input_task);
  schedule_task(&task_queue, update_task);
  ```

### **Advantages of Using the OOP Library**

- **Modularity**: Easy to manage and update different parts of the game.

- **Reusability**: Components can be reused across different projects or modules.

- **Maintainability**: Clear structure makes it easier to maintain and debug.

- **Extensibility**: New features can be added with minimal impact on existing code.

---

## **Final Notes**

- **Compliance with 42 School Norms**: Ensure all code adheres strictly to the school's guidelines, including file naming, function lengths, and prohibited functions.

- **Performance Considerations**: While implementing OOP in C introduces some overhead, careful design (e.g., minimizing indirection, efficient memory management) can mitigate performance issues.

- **Community and Collaboration**: Engage with peers and mentors at 42 School to get feedback and suggestions throughout the development process.

- **Continuous Testing**: Regularly test each component to catch and fix issues early.

---
