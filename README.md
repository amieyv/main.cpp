#include <iostream>
#include <filesystem>
#include <string>
#include <algorithm>

namespace fs = std::filesystem;

// Helper: Convert string to lowercase
std::string toLower(const std::string &str) {
    std::string lower = str;
    std::transform(lower.begin(), lower.end(), lower.begin(), ::tolower);
    return lower;
}

// List files submenu
void listFiles(const fs::path &currentPath) {
    int choice;
    std::cout << "\n=== List Files Menu ===\n";
    std::cout << "[1] List All Files\n";
    std::cout << "[2] List Files by Extension\n";
    std::cout << "[3] List Files by Pattern (e.g., moha*.*)\n";
    std::cout << "Enter choice: ";
    std::cin >> choice;
    std::cin.ignore();

    try {
        if (choice == 1) {
            std::cout << "\nFiles in: " << currentPath << "\n";
            for (const auto &entry : fs::directory_iterator(currentPath)) {
                std::cout << (entry.is_directory() ? "[DIR]  " : "       ")
                          << entry.path().filename().string() << "\n";
            }
        }
        else if (choice == 2) {
            std::string ext;
            std::cout << "Enter extension (e.g., .txt): ";
            std::getline(std::cin, ext);
            ext = toLower(ext);
            for (const auto &entry : fs::directory_iterator(currentPath)) {
                if (!entry.is_directory() && toLower(entry.path().extension().string()) == ext) {
                    std::cout << entry.path().filename().string() << "\n";
                }
            }
        }
        else if (choice == 3) {
            std::string pattern;
            std::cout << "Enter pattern (e.g., moha*.*): ";
            std::getline(std::cin, pattern);
            std::string patternLower = toLower(pattern);

            for (const auto &entry : fs::directory_iterator(currentPath)) {
                std::string filename = toLower(entry.path().filename().string());

                // Simple wildcard match (* only)
                bool match = true;
                size_t starPos = patternLower.find('*');

                if (starPos != std::string::npos) {
                    std::string start = patternLower.substr(0, starPos);
                    std::string end = patternLower.substr(starPos + 1);
                    match = (filename.find(start) == 0 &&
                             filename.rfind(end) == filename.size() - end.size());
                } else {
                    match = (filename == patternLower);
                }

                if (match) {
                    std::cout << entry.path().filename().string() << "\n";
                }
            }
        }
        else {
            std::cout << "Invalid choice.\n";
        }
    }
    catch (const fs::filesystem_error &e) {
        std::cerr << "Error: " << e.what() << "\n";
    }
}

// Create a new directory
void createDirectory(const fs::path &currentPath) {
    std::string dirName;
    std::cout << "Enter new directory name: ";
    std::getline(std::cin, dirName);

    fs::path newDir = currentPath / dirName;

    try {
        if (fs::exists(newDir)) {
            std::cout << "Error: Directory already exists.\n";
        } else {
            if (fs::create_directory(newDir)) {
                std::cout << "Directory created: " << newDir << "\n";
            } else {
                std::cout << "Failed to create directory.\n";
            }
        }
    }
    catch (const fs::filesystem_error &e) {
        std::cerr << "Error creating directory: " << e.what() << "\n";
    }
}

// Change current working directory
fs::path changeDirectory(const fs::path &currentPath) {
    std::string dirName;
    std::cout << "Enter directory to change to (relative or absolute path): ";
    std::getline(std::cin, dirName);

    fs::path newPath = fs::absolute(dirName);

    try {
        if (fs::exists(newPath) && fs::is_directory(newPath)) {
            std::cout << "Changed directory to: " << newPath << "\n";
            return newPath;
        } else {
            std::cout << "Error: Invalid directory.\n";
        }
    }
    catch (const fs::filesystem_error &e) {
        std::cerr << "Error changing directory: " << e.what() << "\n";
    }
    return currentPath;
}

// Main menu
void mainMenu() {
    fs::path currentPath = fs::current_path();
    int choice;

    do {
        std::cout << "\n=== Directory Management System ===\n";
        std::cout << "Current Directory: " << currentPath << "\n";
        std::cout << "[1] List Files\n";
        std::cout << "[2] Create Directory\n";
        std::cout << "[3] Change Directory\n";
        std::cout << "[4] Exit\n";
        std::cout << "Enter choice: ";
        std::cin >> choice;
        std::cin.ignore();

        switch (choice) {
            case 1:
                listFiles(currentPath);
                break;
            case 2:
                createDirectory(currentPath);
                break;
            case 3:
                currentPath = changeDirectory(currentPath);
                break;
            case 4:
                std::cout << "Exiting program...\n";
                break;
            default:
                std::cout << "Invalid choice.\n";
        }
    } while (choice != 4);
}

int main() {
    mainMenu();
    return 0;
}