#Task_6_Java_GUI_ToDo_App

1. **Main Frame (`JFrame`)**

    * I created a `JFrame` named **To-Do List App**.
    * This acts as the main application window with a fixed size of **400×400 pixels**.
    * I used `BorderLayout` to arrange components inside the frame.

2. **Task Input Section**

    * A `JTextField` is used so the user can **type a new task**.
    * Next to it, I placed two buttons:

        * **Add Task** → to add tasks into the list.
        * **Delete Task** → to remove selected tasks.
    * These components are grouped using a `JPanel` with `BorderLayout`.

3. **Task Storage (`DefaultListModel`)**

    * I used a `DefaultListModel<String>` to store tasks dynamically.
    * This structure allows adding and removing items without manually refreshing the UI.

4. **Task Display (`JList`)**

    * Tasks from `DefaultListModel` are displayed using a `JList<String>`.
    * The `JList` automatically updates when tasks are added or deleted.

5. **Scroll Feature (`JScrollPane`)**

    * I placed the `JList` inside a `JScrollPane`.
    * This ensures that even if the number of tasks increases, the user can scroll through them easily.

6. **Add Task Functionality**

    * The **Add Task** button has an `ActionListener`.
    * When clicked, it checks if the text field is not empty.
    * If valid, the text is added to `DefaultListModel`, and the text field is cleared for the next input.

7. **Delete Task Functionality**

    * The **Delete Task** button also has an `ActionListener`.
    * When clicked, it checks if the user has selected a task in the list.
    * If selected, that specific task is removed from the `DefaultListModel`.

8. **Panels and Layout Management**

    * I used a **top panel** (`inputPanel`) to hold the text field and buttons.
    * Inside it, another `buttonPanel` organizes the Add and Delete buttons side by side.
    * The task list with scroll pane is placed at the **center** of the frame.

9. **Window Behavior**

    * I set the close operation with `EXIT_ON_CLOSE` so the program ends when the window is closed.
    * Finally, I used `setVisible(true)` to display the GUI window to the user.

10. **Overall Functionality**

    * The app allows the user to **add tasks, view tasks, and delete tasks** dynamically.
    * It demonstrates the use of **Swing components**, **event handling**, and **layout management** in Java.

---

