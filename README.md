LINEAR ALGEBRA CALCULATOR

A Java-based linear algebra calculator that evaluates matrix operations. It provides a Command-Line Interface and a Swing-based Graphical User Interface, utilizing MATLAB-style syntax for matrix input.

FEATURES

Dual Interfaces: Run as a terminal CLI or a desktop GUI.
Variable Storage: Assign matrices to variables for reuse. The system stores the last output in the ans variable.
MATLAB-Style Syntax: Parse matrices using standard delimiters.
Core Operations: Calculate Reduced Row Echelon Form, inverses, determinants, rank, and nullity using row reduction and cofactor expansion algorithms.

PREREQUISITES

Java Development Kit 8 or higher.

COMPILATION AND EXECUTION

Compile all Java source files in the directory:
javac *.java

Run the CLI version:
java LinearAlgebraCalculator

Run the GUI version:
java LinearAlgebraGUI

MATRIX SYNTAX RULES

Matrices are entered using standard row and column delimiters. Brackets are optional.
Columns: Separate elements using spaces or commas.
Rows: Separate rows using semicolons.

Example: [1 2; 3 4] or 1, 2; 3, 4 represents the 2x2 matrix:
1 2
3 4

COMMANDS

rref: Calculate Reduced Row Echelon Form (Output: Matrix)
inv: Calculate Inverse Matrix (Output: Matrix)
det: Calculate Determinant (Output: Scalar)
rank: Calculate Rank (Output: Scalar)
nullity: Calculate Nullity (Output: Scalar)
eigval: Calculate Eigenvalues (Output: Array. See Note)
eigvec: Calculate Eigenvectors (Output: Matrix. See Note)
examples: Show interactive usage examples (Output: Text)
help: Reprint the help menu (Output: Text)
exit / quit: Terminate the program, CLI only (Output: N/A)

Note: The eigval and eigvec commands are registered in the parser and UI, but their logic in MatrixEquations.java is currently stubbed out and returns empty arrays. These methods require implementation.

USAGE EXAMPLES

Variable Assignment

A = [1 2; 3 4]
[   1.0000   2.0000 ]
[   3.0000   4.0000 ]
Stored in variable: A

Executing Commands

inv A
[  -2.0000   1.0000 ]
[   1.5000  -0.5000 ]

Using Previous Answers

rref ans
[   1.0000   0.0000 ]
[   0.0000   1.0000 ]

Inline Assignment and Execution

B = rref [1 2 3; 4 5 6]
[   1.0000   0.0000  -1.0000 ]
[   0.0000   1.0000   2.0000 ]
Stored in variable: B

CLASS DIAGRAM:

LinearAlgebraCalculator
Fields: Map variables
Methods: main, printHelp, printExamples, processInput, isCommand, parseMatrix, executeCommand, saveAndPrintResult, saveResultOnly, printMatrix
Depends on: MatrixEquations

LinearAlgebraGUI (extends JFrame)
Fields: JTextArea displayArea, JTextField inputField, Map variables
Methods: main, processInputAndClear, display, processInput, isCommand, parseMatrix, executeCommand, saveAndPrintResult, saveResultOnly
Depends on: MatrixEquations, ButtonClickListener

ButtonClickListener (implements ActionListener) [Inner class of LinearAlgebraGUI]
Fields: String textToAppend
Methods: actionPerformed

MatrixEquations
Fields: double EPSILON
Methods: rref, inverseMatrix, cofactorMatrix, transposeMatrix, adjointMatrix, determinant, rank, nullity, eigenvalues, eigenvectors
Depends on: MatrixManipulation

MatrixManipulation
Methods: RowSwitching, MoveToFront, MoveToBack, RowMultiplication, matrixMultiplication, RowAddition, FlipRows, FlipColumns, RemoveRow, RemoveColumn
