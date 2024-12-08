# Disk Indexer

The "Disk Indexer" project is designed for users who struggle with disorganized data on their computers. The application offers intuitive and advanced tools for detecting duplicate files, managing file versions, and identifying the largest files. Additionally, the system allows for content analysis of text files, enabling users to search for specific keywords.  

### **Key features**

1. **Duplicate File Detection** – identifies files with identical content, regardless of their names
2. **File Version Detection** – recognizes different versions of the same file based on names
3. **Display of Largest Files** – identifies files taking up the most disk space
4. **Keyword Search** – analyzes text file content to find key information

The system suggests optimal actions for file organization:
- Deleting duplicate files.
- Grouping all versions of a file into one folder.
- Archiving all versions of a file into a single ZIP file.
- Keeping only the latest or selected file version.

## **Technologies used in the project**

### **Backend**
- Java
- Spring Framework

### **Database**
- MongoDB

### **Frontend**
- React

## **Architecture**

---

![alt text](images/uml.png)

### Collection: `files`

The `files` collection in MongoDB is designed to store metadata about files that the system processes. Each document in this collection represents a single file and includes information such as the file's name, location, size, hash, creation date, and last modification date.

### Fields

- **`_id`**: *(String)*  
  Unique identifier for the file, generated automatically or provided by the application.

- **`fileName`**: *(String)*  
  The name of the file, including its extension.

- **`filePath`**: *(String)*  
  The absolute or relative path to the file on the disk.

- **`size`**: *(Long)*  
  The size of the file in bytes.

- **`hash`**: *(String)*  
  A hash value (e.g., MD5, SHA-256) used to identify duplicate files.

- **`createdAt`**: *(LocalDateTime)*  
  The timestamp indicating when the file was created.

- **`lastModified`**: *(LocalDateTime)*  
  The timestamp indicating the last modification time of the file.

### Example document

Example document in JSON format that might be stored in the `files` collection:

```json
{
  "_id": "64b5f3e25e3b1a001f1c3d2e",
  "fileName": "example-document.txt",
  "filePath": "/home/user/documents/example-document.txt",
  "size": 2048,
  "hash": "a3f5b62d78c2c6d459a77e4a9b7e2f03",
  "createdAt": "2024-12-01T14:30:00",
  "lastModified": "2024-12-06T18:15:00"
}
```

## **Key functions in the project**

### **`FileDocument` Class**

- Represents a file's metadata stored in the database.

### Fields
- `id`: Unique identifier.
- `fileName`: Name of the file.
- `filePath`: Absolute file path.
- `size`: File size in bytes.
- `hash`: MD5 hash of the file.
- `createdAt`: File creation timestamp.
- `lastModified`: Last modified timestamp.

---

### **`FileRepository` Interface**

- Extends `MongoRepository` for database interactions.
- Provides CRUD operations for `FileDocument` objects.

---

### **`FileService` Class**

### `processFolder(String folderPath)`
- **Purpose**: Scans a folder and processes all files within it.
- **Key Steps**:
  1. Validates the folder path.
  2. Recursively processes all files.
  3. Saves metadata into the database.

### `processFilesInFolder(File folder)`
- **Purpose**: Recursively processes files and directories within a folder.

### `createFileDocument(File file)`
- **Purpose**: Creates a `FileDocument` object from a `File`.
- **Key Features**:
  - Computes file metadata including:
    - Name
    - Path
    - Size
    - MD5 hash
    - Created and modified timestamps.

### `computeFileHash(File file)`
- **Purpose**: Generates an MD5 hash for a given file.

### `deleteAllFiles()`
- **Purpose**: Deletes all file records in the database.

### `getAllFiles()`
- **Purpose**: Fetches all files from the database.

### `findDuplicates()`
- **Purpose**: Groups files with the same hash value, identifying duplicates.
- **Returns**: A list of duplicate file groups.

### `findFileVersions(int threshold)`
- **Purpose**: Finds groups of files with similar names based on edit distance.
- **Uses**: `EditDistanceCalculator`.

---

### **`EditDistanceCalculator` Class**

### `calculate(String str1, String str2)`
- **Purpose**: Computes the edit distance (Levenshtein distance) between two strings.
- **Key Features**:
  - Dynamic programming algorithm.
  - Handles insertion, deletion, and substitution operations.

---

### **`FileController` Class**

### `scanFolder(String folderPath)`
- **Endpoint**: `POST /files/scan`
- **Purpose**: Scans the specified folder path and saves file metadata to the database.

### `deleteAllFiles()`
- **Endpoint**: `DELETE /files/deleteAll`
- **Purpose**: Deletes all file records from the database.

### `getAllFiles()`
- **Endpoint**: `GET /files/all`
- **Purpose**: Retrieves all files stored in the database.
- **Returns**: A list of `FileDocument` objects.

### `getDuplicates()`
- **Endpoint**: `GET /files/duplicates`
- **Purpose**: Finds groups of files with identical content based on hash comparison.
- **Returns**: A list of duplicate file groups.

### `getFileVersions(int threshold)`
- **Endpoint**: `GET /files/versions`
- **Purpose**: Identifies file versions based on the edit distance of file names.
- **Parameters**:
  - `threshold`: Maximum edit distance to consider files as versions.
- **Returns**: Groups of similar files.


## **Tests**

### **`FileServiceTest`**

### `testFindDuplicates`
- **Purpose**: Verifies the functionality of the `findDuplicates` method, which groups files with identical hashes.
- **Scenario**:
  - Given three files:
    - `file1` and `file2` have the same hash (`hash123`).
    - `file3` has a different hash (`hash456`).
  - Mocked `fileRepository.findAll()` returns these files.
  - Expected: `file1` and `file2` are grouped as duplicates.
- **Assertions**:
  - One group of duplicates is found.
  - The group contains exactly `file1` and `file2`.

### `testFindFileVersions`
- **Purpose**: Verifies the functionality of the `findFileVersions` method, which groups files with similar names based on edit distance.
- **Scenario**:
  - Given three files:
    - `file1` and `file2` have similar names (`file1.txt` and `file1_v1.txt`).
    - `file3` has a different name (`file2.txt`).
  - Mocked `fileRepository.findAll()` returns these files.
  - Threshold for edit distance is set to `2`.
  - Expected: `file1` and `file2` are grouped as versions.
- **Assertions**:
  - One group of file versions is found.
  - The group contains exactly `file1` and `file2`.

## **Example use case**

![alt text](images/ex1.png)
![alt text](images/ex2.png)
![alt text](images/ex3.png)
![alt text](images/ex4.png)
![alt text](images/ex5.png)

