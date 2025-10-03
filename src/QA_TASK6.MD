# Interview Questions: Java GUI & Design Patterns

## 1. What is Swing?

- Swing is a lightweight GUI toolkit in Java, part of JFC (Java Foundation Classes)
- It provides platform-independent components written entirely in Java, prefixed with 'J' (JButton, JFrame, JPanel)
- Offers pluggable look-and-feel, rich component set, and supports MVC architecture

## 2. Difference between AWT and Swing

**AWT:**
- Platform-dependent, heavyweight components that rely on native OS
- Limited component set with look-and-feel dependent on operating system

**Swing:**
- Platform-independent, lightweight components written in pure Java
- Rich component set with pluggable look-and-feel and MVC architecture support

## 3. What is ActionListener?

- ActionListener is an interface in java.awt.event package used to handle action events
- Contains single method actionPerformed(ActionEvent e) that executes when an event occurs
- Commonly used with components like JButton to respond to user clicks

## 4. How to manage layouts in Java?

- Layout Managers automatically arrange components within containers
- Common layouts: BorderLayout (5 regions), FlowLayout (left-to-right), GridLayout (equal cells), GridBagLayout (flexible grid)
- Set using: `panel.setLayout(new LayoutManager())`

## 5. What is the Event Dispatch Thread?

- EDT is a special thread in Swing responsible for handling all GUI events and updates
- All Swing components must be created and modified from EDT to ensure thread safety
- Long-running tasks should execute on separate threads, updating GUI via SwingUtilities.invokeLater()

## 6. What are the GUI components in Java?

- Basic: JButton, JLabel, JTextField, JTextArea, JCheckBox, JRadioButton
- Containers: JFrame, JDialog, JPanel, JWindow
- Advanced: JTable, JTree, JComboBox, JList, JTabbedPane, JScrollPane, JMenuBar

## 7. How to handle multiple events?

- Use separate ActionListener for each component or implement multiple listener interfaces
- Use single listener and identify event source using e.getSource() or getActionCommand()
- Can use lambda expressions, anonymous inner classes, or named inner classes

## 8. What is JPanel vs JFrame?

**JFrame:**
- Top-level window container with title bar and window controls (close, minimize, maximize)
- Cannot be added to other containers; serves as main application window

**JPanel:**
- Intermediate container used to organize and group components inside JFrame
- Can be added to other containers; used for applying layouts and organizing UI elements

## 9. How to add scroll bar in GUI?

- Use JScrollPane component and add the component that needs scrolling to it
- Example: `JScrollPane scrollPane = new JScrollPane(textArea);` then add scrollPane to frame
- Scrollbars appear automatically when content exceeds visible area; can set policies using VERTICAL_SCROLLBAR_AS_NEEDED

## 10. What is MVC architecture?

- MVC (Model-View-Controller) separates application into three interconnected components
- Model: Manages data and business logic; View: Displays data (UI); Controller: Handles user input and updates Model/View
- Benefits: Separation of concerns, easier maintenance, reusability, and parallel development
