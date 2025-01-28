# Disc Indexer

Disc Indexer is a Java application designed to organize and manage disk files efficiently. It identifies duplicate files using hashing algorithms and provides tools to archive or delete them, helping to save storage space. The application also features a built-in file indexing system that stores metadata in a database, enabling quick access without the need for repeated calculations.

Disc Indexer allows users to search for content within files by keywords. Simply provide a word, and the application will show which files contain it.

---

## Features

- **Duplicate File Detection**: Identifies and removes duplicate files using hashing algorithms.
- **File Indexing**: Stores file metadata in a MongoDB database for fast retrieval.
- **Content Search**: Enables keyword-based search within files.
- **Space Optimization**: Tools to archive or delete unnecessary files to save space.

---

## Prerequisites

1. **Docker**: Required to run MongoDB in a container.
2. **Java 21**: Ensure your system has OpenJDK 21 installed and properly configured.
3. **Node.js & Vite**: For running the React frontend.

---

## Setup and Installation

### MongoDB Setup

1. **Pull the MongoDB Docker Image**:
   ```bash
   docker pull mongo
   ```

2. **Run the MongoDB Container**:
   ```bash
   docker run --name my-mongo-container -d -p 27017:27017 mongo
   ```

3. **Create the Database and Collection**:
   Use MongoDB Compass or a client tool to create:
    - **Database Name**: `spring-test`
    - **Collection Name**: `files`

---




### Starting the Backend Application

1. Navigate to the Backend Directory:
   ```bash
   cd backend
   ```

2. Build the Application:
   Use Gradle to compile the project if not already built:
   ```bash
   ./gradlew build
   ```

3. Run the Application:
   Use the `java` command to start the application:
   ```bash
   java -jar build/libs/disc-indexer-0.0.1-SNAPSHOT.jar
   ```

4. Open your browser and navigate to the default backend API URL: `http://localhost:8080`


5. To access the Swagger API documentation, visit: `http://localhost:8080/docs`


---

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the Vite development server:
   ```bash
   npm run dev
   ```

4. Open your browser and visit the URL displayed in the terminal (e.g., `http://localhost:5173`).

---

## How to Use

1. Launch both the backend and frontend servers.
2. Access the frontend through your browser.
3. Use the search feature to find files containing specific keywords.
4. Identify duplicate files and choose to archive or delete them.

---

## Troubleshooting

- Ensure Docker is running and the MongoDB container is active on port `27017`.
- Verify the database `spring-test` and collection `files` exist in MongoDB.
- Ensure all required dependencies are installed for both the backend and frontend.

---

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
![alt text](images/ex6.png)
![alt text](images/ex7.png)

---

## License

This project is licensed under the [MIT License](LICENSE).
