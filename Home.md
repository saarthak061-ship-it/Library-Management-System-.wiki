Welcome to the Library-Management-System- wiki!
class LibraryItem {
    protected String itemId;
    protected String title;
    protected String author;
    protected boolean isAvailable;

    public LibraryItem(String itemId, String title, String author) {
        this.itemId = itemId;
        this.title = title;
        this.author = author;
        this.isAvailable = true;
    }

    public void issueItem() {
        if (isAvailable) {
            isAvailable = false;
            System.out.println("Item '" + title + "' has been issued.");
        } else {
            System.out.println("Item '" + title + "' is currently unavailable.");
        }
    }

    public void returnItem() {
        isAvailable = true;
        System.out.println("Item '" + title + "' has been returned.");
    }

    public double calculateLateFine(int days) {
        return days * 2.0;
    }

    public void displayDetails() {
        System.out.println("ID: " + itemId + " | Title: " + title + " | Author: " + author + " | Available: " + isAvailable);
    }
}

class Book extends LibraryItem {
    public Book(String itemId, String title, String author) {
        super(itemId, title, author);
    }

    @Override
    public double calculateLateFine(int days) {
        return days * 1.5; // Fine rate for Books
    }
}

class Magazine extends LibraryItem {
    public Magazine(String itemId, String title, String author) {
        super(itemId, title, author);
    }

    @Override
    public double calculateLateFine(int days) {
        return days * 2.5; // Fine rate for Magazines
    }
}

class ResearchPaper extends LibraryItem {
    public ResearchPaper(String itemId, String title, String author) {
        super(itemId, title, author);
    }

    @Override
    public double calculateLateFine(int days) {
        return days * 3.5; // Fine rate for Research Papers
    }
}

public class LibraryManagementApp {
    public static void main(String[] args) {
        Book book = new Book("B101", "Core Java", "Cay Horstmann");
        Magazine mag = new Magazine("M202", "Tech Weekly", "IEEE");

        book.displayDetails();
        book.issueItem();
        System.out.println("Late Fine for 4 days: $" + book.calculateLateFine(4));
        book.returnItem();

        System.out.println();
        mag.displayDetails();
        System.out.println("Late Fine for 4 days: $" + mag.calculateLateFine(4));
    }
}