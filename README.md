# Implementing Virtual Scrolling in the Blazor Scheduler

This quick start project demonstrates how to implement virtual scrolling in the [Blazor Scheduler](https://www.syncfusion.com/scheduler-sdk/blazor-scheduler) to efficiently handle large datasets. It showcases rendering only visible appointments within the viewport to improve performance and responsiveness, serving as a practical guide for building scalable scheduling applications using Syncfusion Blazor components.

## Features

- **Virtual scrolling support** - Demonstrates how to efficiently load and render large volumes of appointment data in the Scheduler.
- **Optimized performance** - Reduces rendering overhead by loading only the visible appointments within the current viewport.
- **Seamless navigation experience** - Allows users to scroll through extensive schedules without noticeable performance degradation.
- **Efficient resource utilization** - Minimizes memory consumption and improves responsiveness when working with large datasets.
- **Large dataset handling** - Supports displaying thousands of appointments while maintaining smooth scrolling and interaction.
- **Dynamic data loading** - Loads scheduler data on demand as users navigate through timeline views.
- **Enhanced user experience** - Provides a fluid scheduling experience with faster rendering and reduced wait times.
- **Timeline view integration** - Demonstrates virtual scrolling capabilities in Scheduler timeline-based views for better scalability.
- **Syncfusion Scheduler integration** - Showcases virtual scrolling features available in the Syncfusion Blazor Scheduler component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (Wasm -> `Scheduler_Virtual_Wasm.csproj` or Server -> `Schedulers_Virtual_Server.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (Wasm -> `Scheduler_Virtual_Wasm.csproj` or Server -> `Schedulers_Virtual_Server.csproj`) file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Usage

This application demonstrates virtual scrolling implementation in the Blazor Scheduler. The virtual scrolling feature automatically activates when working with large appointment datasets, improving rendering performance.

## Documentation

- **Blazor Introduction**: https://blazor.syncfusion.com/documentation/introduction
- **Scheduler Getting Started**: https://help.syncfusion.com/scheduler-sdk/blazor/schedule/getting-started-with-server-app
- **Virtual Scrolling Guide**: https://help.syncfusion.com/scheduler-sdk/blazor/schedule/virtual-scrolling
- **License Registration**: https://blazor.syncfusion.com/documentation/getting-started/license-key/how-to-register-in-an-application

## Online example

- [Virtual Scrolling Demo](https://blazor.syncfusion.com/demos/scheduler/virtual-scrolling?theme=fluent2)

## Support

For questions or issues, please refer to the official Syncfusion documentation or contact Syncfusion support through their website.
