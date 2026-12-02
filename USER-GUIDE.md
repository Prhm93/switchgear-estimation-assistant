# First-time user guide

For someone who has never used Docker or seen the app. An independent personal project: every document, drawing, part and price is invented (synthetic data).

## 1. What this is

The Switchgear Estimation Assistant is a web page that runs on your own computer. You give it a customer's files for a switchboard: a specification, a drawing and a letter. It finds the ratings, parts and quantities, shows their source, and builds a draft quote.

What it is not: a real pricing tool. It is a demo on made-up data, and nothing is priced until a person approves a value.

## 2. Quick start

1. Install Docker Desktop and start it.
2. Open PowerShell and download the code: `git clone https://github.com/Prhm93/switchgear-estimation-assistant.git`, then `cd switchgear-estimation-assistant`.
3. Start the app: `docker compose up --build`.
4. Wait for `Uvicorn running on http://0.0.0.0:8000` (about 2 minutes the first time).
5. Open <http://127.0.0.1:8000/> and click **Try the sample enquiry**.

## 3. What you need

- **Computer:** Windows 10 or 11 (Mac and Linux also work), 8 GB of memory is enough.
- **Memory:** the app is capped at 384 MB and the database at 256 MB. On an 8 GB laptop, limit Docker to 3 GB ([steps](docs/stage-0.md#cap-docker-and-wsl-memory)).
- **Free disk space:** at least 3 GB. Measured: app 0.8 GB, database 0.7 GB, build files 0.6 GB.
- **Internet:** only for the first start (downloads). After that it works offline.
- **GPU or model download:** not needed. Files are read with fixed rules and OCR (reading text from pictures).

## 4. Step by step start

1. **Install Docker Desktop** from docker.com. Restart if asked. Open Docker Desktop and wait until the engine is running. Then open PowerShell (Start menu, type "PowerShell") and type:

   ```powershell
   docker version
   ```

   You should see: two blocks, `Client` and `Server`. No `Server` block means Docker is not running yet.

2. **Get the code.** If you have Git (a tool that downloads code), type:

   ```powershell
   git clone https://github.com/Prhm93/switchgear-estimation-assistant.git
   cd switchgear-estimation-assistant
   ```

   You should see: `Cloning into 'switchgear-estimation-assistant'...`

   Without Git: on the GitHub page click **Code**, then **Download ZIP**. Unzip it, open the folder, type `powershell` in the address bar and press Enter.

3. **Check you are in the right folder.**

   ```powershell
   dir compose.yaml
   ```

   You should see: one line with `compose.yaml`. An error means you are in the wrong folder.

4. **Settings file.** There is nothing to copy. The defaults work as they are.

5. **Start the app.**

   ```powershell
   docker compose up --build
   ```

   You should see: many build lines, and finally `app-1  | INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)`.

   The first start took about 2 minutes on the test laptop (80 s to build, 15 s to be ready), plus the time to download about 1 GB. Later starts took about 10 seconds. Leave this window open: closing it stops the app.

6. **Open the app.** In your web browser go to <http://127.0.0.1:8000/>.

   You should see: the Home page titled "Turn enquiries into checked estimates" with an **Add files** button.

Mac and Linux: use the Terminal app. The commands are the same, but use `ls` instead of `dir`.

## 5. First five minutes

There are two ways in.

- **The sample.** On Home, scroll to the bottom and click **Try the sample enquiry**. The Files page shows each of its four files with a spinner, then "read". After about 20 seconds it moves on to Check by itself (or click **Go to Check**).
- **Your own files.** On Home click **Add files**, pick them, then click **Read these files**. A Review page opens: click **Yes, these are right** or **Check one by one**, then **Make quote**. Click **All details of this enquiry** for the tabs below.
- **New enquiry page.** No button leads here: type <http://127.0.0.1:8000/enquiries/new>. Drop files, or type a short note, and click **Start**.
- **Summary.** Click **Summary** in the tabs. Six tiles, such as "Do they agree?" and "Estimated cost". Click one for the detail.
- **To check.** Click **2 Check**. **To check** lists the values that wait for you. Where the files disagree, click **Use this** on the right side, or **Type another value**. **Accept all ... agreeing values**, then **Yes, approve**, approves the safe ones in one go.
- **Ask.** On Summary, type a question in the **Ask** box, for example "What is the fault level?", and click **Ask**. You should see: `specification.pdf, page 4 says: "3.4 Prospective fault level: 36 kA for 1 s."`
- **Quote.** Click **3 Quote**: the draft total and line items, from approved values only. **Export Word report** downloads it.
- **Health.** Click **System status** at the bottom of any page. You should see "Application: Running, version 0.0.1" and "Database: Connected".

## 6. What the colours mean

- **Blue outline** on the drawing: read by the rules. A blue label means "Needs review".
- **Yellow outline** on the drawing: read from a picture, needs review. A yellow label means "Missing".
- **Green**: a symbol found on the drawing, or a value that is high confidence or approved.
- **Red**: a conflict. Two files disagree, and both are shown side by side.

Why approve first: the app can misread a file. Only approved values reach the quote, and prices come only from the parts catalogue.

## 7. Stop, start again, reset

- **Stop:** press Ctrl+C in the PowerShell window. Or, from the code folder:

  ```powershell
  docker compose stop
  ```

  Your enquiries are kept.

- **Start again:** `docker compose up` (add `--build` after you download new code).

- **Reset to a clean state:**

  ```powershell
  docker compose down -v
  ```

  This deletes every enquiry, every uploaded file and the whole database, also those of any other copy of this app on the computer. It cannot be undone. Only use it to start from nothing.

  You should see: lines ending `Removed`. After the next start, Enquiries is empty.

## 8. If something goes wrong

1. **"failed to connect to the docker API" or "daemon is running".** Docker Desktop is not started. Open it and wait for "Engine running", then try again.
2. **Docker Desktop says WSL or virtualisation is off.** WSL is the Windows part Docker runs in. In PowerShell as administrator type `wsl --install`, restart, and turn on virtualisation in the BIOS if Docker still asks.
3. **"ports are not available ... 127.0.0.1:8000 ... bind"** (or 5432). Another program uses that port; 5432 is often a local PostgreSQL. Find it with `netstat -ano | findstr :8000` (the last number is its process id), close it, and start again.
4. **The first start looks stuck.** It is still downloading. Wait for `Uvicorn running`.
5. **The page says "Unable to connect".** The app is not running. Check the PowerShell window still runs and the address is exactly `http://127.0.0.1:8000/`.
6. **"no configuration file provided: not found".** You are in the wrong folder. Go to the folder with `compose.yaml` (section 4, step 3).
7. **The build stops with `"/data/projects/showcase": not found`.** Part of the code is missing. Download it again and run `docker compose up --build`.
8. **"no space left on device".** The disk is full. Free space, or run `docker system prune` to delete unused images.
9. **"permission denied" on Linux.** Your user may not use Docker. Run `sudo usermod -aG docker $USER`, then log out and in.
10. **"... was not accepted: File type .txt is not accepted."** Only PDF, DXF, DOCX, PNG and JPG files up to 25 MB, and PDFs up to 60 pages, are taken.

## 9. Known limits

- Tested only on invented files, never real drawings.
- It can mistake one breaker type for another (ACB read as MCCB).
- The app reads files with rules and OCR. Model results exist only as saved runs.
- The Ask box sometimes quotes an unrelated passage. The file and page are always shown, so you can check.
- There is no login. The app only listens on your own computer.

## 10. Words used in this guide

- **Docker / container:** Docker runs the app and its database in sealed boxes called containers.
- **Port:** a numbered door on your computer. This app uses 8000.
- **OCR:** reading text from a picture.
- **Enquiry:** one customer request and its files.
- **Value:** one fact read from the files, such as a rating or a quantity.
- **Approve:** you confirm a value is right, so it can be priced.
- **Conflict:** two files give different values for the same thing.
