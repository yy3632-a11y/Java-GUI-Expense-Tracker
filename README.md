
import javax.swing.*;
import java.awt.*;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.ArrayList;

public class JavaGUIApplication extends JFrame {
    private final JTextField nameField = new JTextField(18);
    private final JTextField amountField = new JTextField(12);
    private final JTextArea expenseArea = new JTextArea(12, 38);
    private final JLabel totalLabel = new JLabel("Total: $0.00");
    private final ArrayList<Expense> expenses = new ArrayList<>();


    private static class Expense {
        final String name;
        final BigDecimal amount;

        Expense(String name, BigDecimal amount) {
            this.name = name;
            this.amount = amount;
        }
    }

    public JavaGUIApplication() {
        super("Expense Tracker");

        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        JPanel main = new JPanel(new BorderLayout(10, 10));
        main.setBorder(
            BorderFactory.createEmptyBorder(15, 15, 15, 15)
        );

        JPanel inputs = new JPanel(new GridLayout(2, 2, 8, 8));
        inputs.add(new JLabel("Expense name:"));
        inputs.add(nameField);
        inputs.add(new JLabel("Amount ($):"));
        inputs.add(amountField);

        main.add(inputs, BorderLayout.NORTH);

     
        expenseArea.setEditable(false);
        main.add(new JScrollPane(expenseArea), BorderLayout.CENTER);

       
        JButton addButton = new JButton("Add Expense");
        JButton clearButton = new JButton("Clear All");

        JPanel buttons = new JPanel(new FlowLayout(FlowLayout.LEFT));
        buttons.add(addButton);
        buttons.add(clearButton);

        JPanel bottom = new JPanel(new BorderLayout());
        bottom.add(buttons, BorderLayout.WEST);
        bottom.add(totalLabel, BorderLayout.EAST);

        main.add(bottom, BorderLayout.SOUTH);


        addButton.addActionListener(e -> addExpense());

        clearButton.addActionListener(e -> {
            expenses.clear();
            nameField.setText("");
            amountField.setText("");
            refreshDisplay();
        });

        setContentPane(main);
        getRootPane().setDefaultButton(addButton);
        pack();
        setLocationRelativeTo(null);
    }

    private void addExpense() {
        String name = nameField.getText().trim();

        try {
            if (name.isEmpty()) {
                throw new IllegalArgumentException(
                    "Please enter an expense name."
                );
            }

            BigDecimal amount = new BigDecimal(
                amountField.getText().trim()
            );

            if (amount.signum() <= 0) {
                throw new IllegalArgumentException(
                    "Amount must be greater than zero."
                );
            }

            amount = amount.setScale(
                2, RoundingMode.UNNECESSARY
            );

            expenses.add(new Expense(name, amount));
            refreshDisplay();

            nameField.setText("");
            amountField.setText("");
            nameField.requestFocusInWindow();

        } catch (NumberFormatException ex) {
            showError("Please enter a valid numeric amount.");

        } catch (ArithmeticException ex) {
            showError(
                "Please enter an amount with at most two decimal places."
            );

        } catch (IllegalArgumentException ex) {
            showError(ex.getMessage());
        }
    }


    private void showError(String message) {
        JOptionPane.showMessageDialog(
            this,
            message,
            "Invalid Input",
            JOptionPane.ERROR_MESSAGE
        );
    }


    private void refreshDisplay() {
        StringBuilder output = new StringBuilder();
        BigDecimal total = BigDecimal.ZERO.setScale(2);

        for (Expense expense : expenses) {
            output.append(expense.name)
                  .append(" - $")
                  .append(expense.amount.toPlainString())
                  .append('\n');

            total = total.add(expense.amount);
        }

        expenseArea.setText(output.toString());
        totalLabel.setText("Total: $" + total.toPlainString());
    }

   
    public static void main(String[] args) {
        SwingUtilities.invokeLater(
            () -> new JavaGUIApplication().setVisible(true)
        );
    }
}
