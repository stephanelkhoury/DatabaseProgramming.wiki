# 📊 Creating Entity Relationship Diagrams with Draw.io

**Topic:** How to Create ER Diagrams Using Draw.io  
**Overview:** This lecture provides a step-by-step demonstration of using Draw.io, a free web-based drawing tool, to create clear and organized entity relationship (ER) diagrams. The demonstration covers the entire process—from opening the website to designing entities, defining attributes, and connecting relationships with the appropriate cardinality.

---

## 1. Introduction to Draw.io

- **What is Draw.io?**
  - A free, web-based diagramming tool that requires no software installation.
  - Allows users to create various diagrams (flowcharts, ER diagrams, UML, etc.) directly in any web browser.
  
- **Why use Draw.io for ER Diagrams?**
  - Accessible from any computer with an Internet connection.
  - User-friendly interface with an organized toolbar, left-side shape library, and a properties pane on the right.
  - Alternatives like Microsoft Visio have been used for decades, but Draw.io is gaining popularity due to its ease of access and flexibility.

- **Initial Setup:**
  - Open your web browser and navigate to the Draw.io website (URL provided by Dr. Soper).
  - Upon loading, choose where you want to save your diagrams (e.g., select “Decide later” to start immediately).

---

## 2. Overview of the Draw.io Interface

- **Main Components:**
  - **Drawing Canvas (Center):** The workspace where you build your diagram.
  - **Shape Library (Left Pane):** Contains a variety of shapes; collapse the general shapes and expand the "Entity Relation" set to access specific ER diagram shapes.
  - **Properties Panel (Right Pane):** Used to edit style, format text, and change properties such as font (bold for required fields), line style, and size of the elements.
  - **Toolbar (Top):** Offers options to save, export, and open diagrams.

---

## 3. Creating Your ER Diagram

### 3.1. Adding Entities

- **Step-by-Step:**
  1. **Drag Entity Shapes:** From the left pane (ensure the Entity Relation set is expanded), drag an entity shape onto the canvas.
  2. **Rename Entities:**
     - Double-click on the entity title to rename it (e.g., change from the default name to "Department").
     - Rename the primary key label if needed.
  3. **Example:** For this demonstration, create four entities to represent the database design:
     - **Department**
     - **Employee**
     - **Skill**
     - **Employee Skill** (associative entity)

### 3.2. Defining Attributes

- **For the Department Entity:**
  - Add attributes such as `Department ID` (primary key), `Name`, and `Phone`.
  - Mark required attributes (e.g., use bold formatting via the text style settings).

- **For the Employee Entity:**
  - Change the entity name to "Employee" and update the primary key.
  - Define attributes: `First Name`, `Last Name`, and `Email`.
  - Add a foreign key to link the Employee to a Department:
    - Duplicate an attribute (by right-clicking and selecting "Duplicate" or using Ctrl+Enter) if necessary.
    - Rename it (e.g., “Department ID” as a foreign key).
    - Mark it with an indicator (e.g., type "FK" next to the attribute) to note its role in linking to the Department entity.

- **For the Skill Entity:**
  - Create an entity named "Skill" to store descriptions of employee skills.
  - Define attributes relevant to skills (e.g., Skill ID as the primary key, Skill Name).

- **For the Employee Skill Entity:**
  - Since this entity represents a many-to-many relationship between Employee and Skill, its primary key is composed of:
    - The primary key from the Employee entity.
    - The primary key from the Skill entity.
  - Mark both these fields as foreign keys.
  - Add an extra attribute (e.g., `Skill Level`) to capture additional information about the association.

### 3.3. Adding and Styling Relationship Lines

- **Establishing Connections:**
  - **Drag Relationship Lines:** From the shape library, drag a relationship line onto the canvas.
  - **Connecting Entities:** 
    - Connect the Department entity to the Employee entity:
      - Drag one end of the line to the primary key (Department ID) in the Department entity.
      - Drag the other end to the foreign key (Department ID) in the Employee entity.
    - Use the same method to connect:
      - Employee to Employee Skill.
      - Skill to Employee Skill.
    
- **Modifying Cardinality:**
  - Use the style tab (right pane) to adjust the cardinality symbols on relationship lines.
  - For example, set a “one-and-only-one” cardinality at one end and “zero-to-many” at the other.
  - To save time, you can copy and paste relationship lines:
    - Use standard keyboard shortcuts (Ctrl+C and Ctrl+V) to duplicate an existing line, then reposition and reconnect as necessary.

### 3.4. Finalizing Diagram Details

- **Marking the Associative Entity:**
  - Select the Employee Skill entity and adjust its style to indicate that it is a weak (associative) entity—e.g., use rounded corners or a different border style.
  
- **Designating Relationship Type:**
  - Change the appearance of the relationship between Department and Employee:
    - If it is non-identifying (the primary key from Department is not part of Employee’s primary key), select the line and change the line pattern to dashed using the style tab.

- **Saving and Exporting:**
  - **Save Diagram:** You can save the diagram for later editing by choosing File > Save As.
  - **Export Diagram:** To share the diagram, export it as an image (PNG, JPG, etc.) via File > Export As.

---

## 4. Summary

- **Tool Advantage:** Draw.io provides a free, web-based option with a user-friendly interface for creating ER diagrams.
- **Process Recap:**
  - Open Draw.io and set up your workspace.
  - Drag and drop entity shapes, rename them, and define attributes (including primary and foreign keys).
  - Use the relationship line tools to connect entities.
  - Adjust cardinality symbols and style properties to match the intended data model.
  - Save or export your diagram as needed.
  
By following these steps, you can create clear and precise entity relationship diagrams that accurately represent your database design.

---

*End of Lecture – How to Create ER Diagrams Using Draw.io*

