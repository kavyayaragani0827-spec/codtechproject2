import os
import shutil
from pathlib import Path

FILE_CATEGORIES = {
    "Images": [".jpg", ".jpeg", ".png", ".gif", ".bmp"],
    "Documents": [".pdf", ".docx", ".doc", ".txt", ".xlsx", ".csv"],
    "Videos": [".mp4", ".mkv", ".avi", ".mov"],
    "Archives": [".zip", ".rar", ".7z"]
}

def organize_folder(target_directory):
    target_path = Path(target_directory)
    
    if not target_path.exists() or not target_path.is_dir():
        print(f"Error: '{target_directory}' is not a valid directory.")
        return

    print(f"Scanning: {target_path.resolve()}\n" + "-"*40)
    moved_count = 0
    
    for item in target_path.iterdir():
        if item.is_dir() or not item.suffix:
            continue
            
        file_extension = item.suffix.lower()
        destination_category = "Others"
        
        for category, extensions in FILE_CATEGORIES.items():
            if file_extension in extensions:
                destination_category = category
                break
                
        category_folder_path = target_path / destination_category
        category_folder_path.mkdir(exist_ok=True)
        
        destination_file_path = category_folder_path / item.name
        
        if destination_file_path.exists():
            base_name = item.stem
            counter = 1
            while destination_file_path.exists():
                destination_file_path = category_folder_path / f"{base_name}_{counter}{file_extension}"
                counter += 1
                
        try:
            shutil.move(str(item), str(destination_file_path))
            print(f"Moved: {item.name} -> {destination_category}/{destination_file_path.name}")
            moved_count += 1
        except Exception as e:
            print(f"Failed to move {item.name}: {e}")

    print("-"*40 + f"\nDone! Organized {moved_count} files.")

if __name__ == "__main__":
    folder_to_clean = input("Enter path: ").strip()
    organize_folder(folder_to_clean)
