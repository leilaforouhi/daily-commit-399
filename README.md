
from pathlib import Path
from collections import Counter
import re

PATTERNS = {
    "CREATE": r"\bCREATE\s+(?:TABLE|DATABASE|INDEX)\b",
    "INSERT": r"\bINSERT\s+INTO\b",
    "UPDATE": r"\bUPDATE\b",
    "DELETE": r"\bDELETE\s+FROM\b",
    "SELECT": r"\bSELECT\b",
    "ALTER": r"\bALTER\s+TABLE\b"
}

def analyze_sql_file(file_path):
    try:
        content = file_path.read_text(
            encoding="utf-8",
            errors="replace"
        )

        results = Counter()

        for command, pattern in PATTERNS.items():
            results[command] = len(
                re.findall(pattern, content, re.IGNORECASE)
            )

        return results

    except OSError as error:
        print(f"Cannot read {file_path.name}: {error}")
        return None

def analyze_folder(folder):
    folder = Path(folder)

    if not folder.is_dir():
        print("Invalid folder path.")
        return

    files = list(folder.rglob("*.sql"))

    if not files:
        print("No SQL files found.")
        return

    total = Counter()
    total_size = 0

    print("\n--- SQL Database Analysis ---")

    for file_path in files:
        result = analyze_sql_file(file_path)

        if result is None:
            continue

        size = file_path.stat().st_size
        total_size += size
        total.update(result)

        print(f"\nFile: {file_path.name}")
        print(f"Size: {size / 1024:.2f} KB")

        for command, count in result.items():
            print(f"{command}: {count}")

    print("\n--- Overall Summary ---")
    print(f"SQL files: {len(files)}")
    print(f"Total size: {total_size / 1024:.2f} KB")

    for command, count in total.items():
        print(f"Total {command}: {count}")

def main():
    folder = input("Enter SQL backup folder: ").strip()
    analyze_folder(folder)

if __name__ == "__main__":
    main()
