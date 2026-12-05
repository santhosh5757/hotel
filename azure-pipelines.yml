trigger:
  branches:
    include:
      - main # Runs automatically when code is pushed to the main branch

pool:
  vmImage: 'ubuntu-latest' # Uses a Linux build agent

variables:
  buildConfiguration: 'Release'
  projectPath: '**/HotelBookingSystem.csproj' # Update to match your project file

stages:
- stage: BuildAndTest
  displayName: 'Build and Test Application'
  jobs:
  - job: BuildJob
    steps:
    # 1. Install .NET SDK
    - task: UseDotNet@2
      displayName: 'Install .NET 8 SDK'
      inputs:
        packageType: 'sdk'
        version: '8.0.x'

    # 2. Restore NuGet packages
    - task: DotNetCoreCLI@2
      displayName: 'Restore Dependencies'
      inputs:
        command: 'restore'
        projects: '$(projectPath)'

    # 3. Build the Hotel Booking app
    - task: DotNetCoreCLI@2
      displayName: 'Build Project'
      inputs:
        command: 'build'
        projects: '$(projectPath)'
        arguments: '--configuration $(buildConfiguration) --no-restore'

    # 4. Run Unit Tests (e.g., room availability & pricing logic)
    - task: DotNetCoreCLI@2
      displayName: 'Run Unit Tests'
      inputs:
        command: 'test'
        projects: '**/*Tests.csproj'
        arguments: '--configuration $(buildConfiguration) --no-build'

    # 5. Package the app for deployment
    - task: DotNetCoreCLI@2
      displayName: 'Publish Artifacts'
      inputs:
        command: 'publish'
        publishWebProjects: true
        arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)'
        zipAfterPublish: true

    # 6. Upload the packaged zip file to Azure Pipelines
    - task: PublishBuildArtifacts@1
      displayName: 'Upload Build Artifact'
      inputs:
        PathtoPublish: '$(Build.ArtifactStagingDirectory)'
        ArtifactName: 'hotel-booking-drop'
