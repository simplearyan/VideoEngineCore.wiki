# Building Your Video Editor: Step 1 - The Core Engine

This guide provides the first concrete steps to building the backend of your video editor. We will create a simple C# application that can control FFmpeg to read and manipulate video files.

### Prerequisites

Visual Studio 2022: Download the free Community Edition from Microsoft. Make sure to install the ".NET desktop development" workload.

FFmpeg: You need the actual FFmpeg program files.

Go to the official FFmpeg website: [ffmpeg.org](https://ffmpeg.org/download.html)

Go to the Windows builds section. The gyan.dev builds are a great choice.

Download the latest "full" build zip file.

Unzip the file. Inside the bin folder, you will find ffmpeg.exe, ffprobe.exe, and ffplay.exe. Keep these handy.

### Step 1: Create Your C# Project

* Open Visual Studio.

* Select "Create a new project".

* Search for and select "Console App" (using C#). Click Next.

* Name your project something like VideoEngineCore. Click Next.

* Choose the latest .NET framework (e.g., .NET 8.0). Click Create.

### Step 2: Add FFmpeg to Your Project

* 1. In the Solution Explorer in Visual Studio (usually on the right), right-click on your VideoEngineCore project.

* 1. Go to Add > New Folder and name it ffmpeg.

* 1. Copy the ffmpeg.exe and ffprobe.exe files you downloaded earlier into this new ffmpeg folder within your project directory.

* 1. In the Solution Explorer, right-click each of those .exe files and go to Properties.

* 1. Change the "Copy to Output Directory" setting to "Copy if newer". This ensures FFmpeg is available when you run your program.

### Step 3: Install an FFmpeg Wrapper Library

* We need a library to easily control FFmpeg from C#. We will use a popular one called FFMpegCore.

* In Visual Studio, go to Tools > NuGet Package Manager > Manage NuGet Packages for Solution....

* Go to the "Browse" tab.

* Search for FFMpegCore.

* Select it, check the box next to your project on the right, and click "Install". Accept any license agreements.

### Step 4: Write Your First Code (Getting Video Info)

Now let's write the code to use our setup. Replace all the code in your Program.cs file with the following.

Important: Before you run, create a folder named C:\videos\ on your computer and place a short .mp4 video file in it named test.mp4.

```
// Program.cs
using FFMpegCore;
using System.Threading.Tasks;
using System;
using System.IO;

class Program
{
    static async Task Main(string[] args)
    {
        // Set the path to the ffmpeg executables you added to your project.
        // This makes sure the program knows where to find FFmpeg.
        GlobalFFOptions.Configure(options => options.BinaryFolder = Path.Combine(AppContext.BaseDirectory, "ffmpeg"));

        // The video file we want to analyze.
        string inputPath = @"C:\videos\test.mp4";

        Console.WriteLine("--- Video Editor Core Engine ---");

        if (!File.Exists(inputPath))
        {
            Console.WriteLine($"Error: The video file was not found at '{inputPath}'");
            Console.WriteLine("Please create the folder C:\\videos and place a file named test.mp4 inside.");
            return;
        }

        try
        {
            Console.WriteLine($"Analyzing file: {inputPath}");

            // Use FFProbe (via the wrapper) to get media information.
            var mediaInfo = await FFProbe.AnalyseAsync(inputPath);

            // Get file size directly from the file system for robustness across library versions.
            var fileInfo = new FileInfo(inputPath);
            double sizeInMb = Math.Round(fileInfo.Length / 1024.0 / 1024.0, 2);

            Console.WriteLine("\n--- Media Information ---");
            Console.WriteLine($"Format: {mediaInfo.Format.FormatName}");
            Console.WriteLine($"Duration: {mediaInfo.Duration}");
            Console.WriteLine($"Size: {sizeInMb} MB");

            if (mediaInfo.PrimaryVideoStream != null)
            {
                Console.WriteLine("\n--- Video Stream ---");
                Console.WriteLine($"Codec: {mediaInfo.PrimaryVideoStream.CodecName}");
                Console.WriteLine($"Dimensions: {mediaInfo.PrimaryVideoStream.Width}x{mediaInfo.PrimaryVideoStream.Height}");
                Console.WriteLine($"Frame Rate: {mediaInfo.PrimaryVideoStream.AvgFrameRate}");
            }

            if (mediaInfo.PrimaryAudioStream != null)
            {
                Console.WriteLine("\n--- Audio Stream ---");
                Console.WriteLine($"Codec: {mediaInfo.PrimaryAudioStream.CodecName}");
                Console.WriteLine($"Sample Rate: {mediaInfo.PrimaryAudioStream.SampleRateHz} Hz");
                Console.WriteLine($"Channels: {mediaInfo.PrimaryAudioStream.Channels}");
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"An error occurred: {ex.Message}");
        }

        Console.WriteLine("\nPress any key to exit.");
        Console.ReadKey();
    }
}

```

### Step 5: Run Your Program!

* Press the "Start" button (the green play icon) in Visual Studio. A console window will appear, analyze your test.mp4 file, and print out all of its technical details.

* What You've Accomplished
* You have successfully built the absolute core of a video editor. You have a program that can:

* Programmatically locate and control the FFmpeg engine.

* Target a specific media file.

* Read and understand the properties of that file.

This is the foundation for everything that comes next. The next step would be to use FFMpeg (instead of FFProbe) to actually modify the video, which will be driven by the JSON data structure from the roadmap.