# First-time user guide

For someone who has never used Docker or seen the app. An independent personal project: every document, drawing, part and price is invented (synthetic data).

## 1. What this is

The Switchgear Estimation Assistant is a web page that runs on your own computer. You give it a customer's files for a switchboard: a specification, a drawing and a letter. It finds the ratings, parts and quantities, shows where each came from, and builds a draft quote.

What it is not: a real pricing tool. It is a demo on made-up data. Nothing is priced until a person approves a value.

## 2. Quick start

1. Install Docker Desktop and start it.
2. Download the code (section 4, step 2).
3. Open PowerShell in the code folder.
4. Type `docker compose up --build` and wait for `Uvicorn running on http://0.0.0.0:8000`.
5. Open <http://127.0.0.1:8000/> and click **Try the sample enquiry**.

## 3. What you need

- **Computer:** Windows 10 or 11 (Mac and Linux also work). The app was built on a laptop with 8 GB of memory.
- **Docker Desktop:** a free program that runs the app and its database in sealed boxes called containers.
- **Memory:** the app is capped at 384 MB and the database at 256 MB. On an 8 GB laptop, limit Docker to 3 GB ([steps](stage-0.md#cap-docker-and-wsl-memory)).
- **Free disk space:** [NEED FROM ME]. The database image alone was 621 MB when measured.
- **Internet:** only for the first start (downloads). After that it works offline.
- **GPU or model download:** not needed. Files are read with fixed rules and OCR (reading text from pictures).

## 4. Step by step start

1. **Install Docker Desktop** from docker.com. Restart if asked. Open Docker Desktop and wait until the engine is running. Then open PowerShell (Start menu, type "PowerShell") and type:

   ```powershell
   docker version
   ```

   You should see: two blocks, `Client` and `Server`. If there is no `Server` block, Docker is not running yet.

2. **Get the code.** If you have Git (a tool that downloads code), type:

   ```powershell
   git clone https://github.com/Prhm93/switchgear-estimation-assistant.git
   cd switchgear-estimation-assistant
   ```

   You should see: `Cloning into 'switchgear-estimation-assistant'...` and then a new prompt.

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

   You should see: many download and build lines, then lines starting `app-1` and finally `Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)`.

   The first start downloads and builds everything ([NEED FROM ME: measured time]). Later starts are much faster. Leave this window open: closing it stops the app.

6. **Open the app.** In your web browser go to <http://127.0.0.1:8000/>.

   You should see: the Home page titled "Turn enquiries into checked estimates" with an **Add files** button.

Mac and Linux: use the Terminal app instead of PowerShell. The commands are the same. Use `ls compose.yaml` instead of `dir`.

## 5. First five minutes

- **Home.** Scroll to the bottom and click **Try the sample enquiry**. An invented enquiry with four files is loaded and read.
- **Files.** Each file shows a line with its state while it is read. When all are read the page moves on to Check by itself, or click **Go to Check**.
- **New enquiry and upload.** For your own files, click **Add files** on Home, pick them, then click **Read these files**. A Review page shows one card at a time: click **Approve** or **Change**, then **Make quote**. The page at `/enquiries/new` also lets you drop files, type a short note and click **Start**.
- **Summary.** Click **Summary** in the tabs. Six tiles, such as "Do they agree?" and "Estimated cost". Click one for the detail.
- **To check.** Click **2 Check**. "To check" lists the values that wait for you. Where the files disagree, click **Use this** under the right side, or **Type another value**. Click **Accept all** only for agreeing values you trust.
- **Ask.** On Summary, type a question in the **Ask** box, for example "What IP rating is asked for?", and click **Ask**. The answer quotes the file and page.
- **Quote.** Click **3 Quote**: the draft total and line items, from approved values only. **Export Word report** downloads it.
- **Health.** Click **System status** at the bottom of any page. You should see "Application: Running" and "Database: Connected".

## 6. What the colours mean

- **Blue outline** on the drawing: read by the rules. A blue label means "Needs review".
- **Yellow outline** on the drawing: read from a picture, needs review. A yellow label means "Missing".
- **Green**: a symbol was found on the drawing, or a value is high confidence or approved.
- **Red**: a conflict. Two files disagree, and both are shown side by side.

Why approve first: the app can misread a file. A value only reaches the quote when a person approves it, and prices come only from the parts catalogue.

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

  This deletes every enquiry, every uploaded file and the whole database. It cannot be undone. Only use it when you want to start from nothing.

## 8. If something goes wrong

1. **"failed to connect to the docker API" or "daemon is running".** Docker Desktop is not started. Open it and wait for "Engine running", then try again.
2. **Docker Desktop says WSL or virtualisation is off.** WSL is the Windows part Docker runs in. In PowerShell as administrator type `wsl --install`, restart, and turn on virtualisation in the BIOS if Docker still asks.
3. **"port is already allocated" for 8000 or 5432.** Another program uses that port (5432 is often a local PostgreSQL). Close it, or find it with `netstat -ano | findstr :8000`.
4. **The first start looks stuck.** It is still downloading. Wait for `Uvicorn running`.
5. **The page will not load.** Check the PowerShell window still runs and the address is exactly `http://127.0.0.1:8000/`.
6. **"The sample files are not installed with this copy of the app."** The `data/projects/showcase` folder is missing. Download the code again and run `docker compose up --build`.
7. **"no space left on device".** The disk is full. Free space, or run `docker system prune` to delete unused images.
8. **"permission denied" on Linux.** Your user may not use Docker. Run `sudo usermod -aG docker $USER`, then log out and in.
9. **A file is "not accepted".** Only PDF, DXF, DOCX, PNG and JPG files up to 25 MB, and PDFs up to 60 pages, are taken.

## 9. Known limits

- It has only been tested on invented files, never real drawings.
- It can mistake one breaker type for another (ACB read as MCCB).
- Model results come from saved runs. Live in the app, files are read by rules and OCR.
- The Ask box sometimes quotes an unrelated passage. The file and page are always shown, so you can check.
- There is no login. The app only listens on your own computer.

## 10. Words used in this guide

- **Docker / container:** a program that runs software in a sealed box, the same on every computer.
- **PowerShell / Terminal:** the window where you type commands.
- **Port:** a numbered door on your computer. This app uses 8000.
- **OCR:** reading text from a picture.
- **Enquiry:** one customer request and its files.
- **Value:** one fact read from the files, such as a rating or a quantity.
- **Approve:** you confirm a value is right, so it can be priced.
- **Conflict:** two files give different values for the same thing.
