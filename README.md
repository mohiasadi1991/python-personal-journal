import json
from pathlib import Path
from datetime import datetime

FILE = Path("journal.json")

def load_entries():
    if FILE.exists():
        try:
            data = json.loads(FILE.read_text(encoding="utf-8"))
            return data if isinstance(data, list) else []
        except (json.JSONDecodeError, OSError):
            print("Could not load journal data.")
    return []

def save_entries(entries):
    FILE.write_text(
        json.dumps(entries, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )

def add_entry(entries):
    print("\n--- New Journal Entry ---")

    title = input("Entry title: ").strip()

    if not title:
        print("Title cannot be empty.")
        return

    print("Write your entry. Type END on a new line to finish.")

    lines = []

    while True:
        line = input()
        if line.strip().upper() == "END":
            break
        lines.append(line)

    content = "\n".join(lines).strip()

    if not content:
        print("Entry content cannot be empty.")
        return

    entry = {
        "id": max(
            (item.get("id", 0) for item in entries),
            default=0
        ) + 1,
        "title": title,
        "content": content,
        "date": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    }

    entries.append(entry)
    save_entries(entries)
    print("Journal entry saved successfully!")

def view_entries(entries):
    if not entries:
        print("Your journal is empty.")
        return

    print("\n--- Journal Entries ---")

    for entry in entries:
        print(f"\nID: {entry['id']}")
        print(f"Title: {entry['title']}")
        print(f"Date: {entry['date']}")
        print(f"Content: {entry['content']}")

def search_entries(entries):
    keyword = input("Search keyword: ").strip().lower()

    if not keyword:
        print("Search keyword cannot be empty.")
        return

    results = [
        entry for entry in entries
        if keyword in entry["title"].lower()
        or keyword in entry["content"].lower()
    ]

    if not results:
        print("No matching entries found.")
        return

    print("\n--- Search Results ---")

    for entry in results:
        print(f"\nID: {entry['id']}")
        print(f"Title: {entry['title']}")
        print(f"Date: {entry['date']}")
        print(f"Content: {entry['content']}")

def delete_entry(entries):
    if not entries:
        print("No entries to delete.")
        return

    view_entries(entries)

    try:
        entry_id = int(input("\nEnter entry ID to delete: "))
    except ValueError:
        print("Please enter a valid ID.")
        return

    for entry in entries:
        if entry["id"] == entry_id:
            entries.remove(entry)
            save_entries(entries)
            print("Entry deleted successfully!")
            return

    print("Entry not found.")

def show_statistics(entries):
    total = len(entries)

    total_words = sum(
        len(entry["content"].split())
        for entry in entries
    )

    print("\n--- Journal Statistics ---")
    print(f"Total entries: {total}")
    print(f"Total words: {total_words}")

    if entries:
        print(f"Latest entry: {entries[-1]['date']}")

def main():
    entries = load_entries()

    while True:
        print("\n=== Python Personal Journal ===")
        print("1. Add new entry")
        print("2. View all entries")
        print("3. Search entries")
        print("4. Delete an entry")
        print("5. View statistics")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_entry(entries)
        elif choice == "2":
            view_entries(entries)
        elif choice == "3":
            search_entries(entries)
        elif choice == "4":
            delete_entry(entries)
        elif choice == "5":
            show_statistics(entries)
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
