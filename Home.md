## Getting started

### Compatibility

DrumkitX is compatible with Windows Phone 8. Windows Phone 7 is not supported, as the application is specifically demonstrating the use of the new Direct3D and XAudio2 APIs available in Windows Phone 8.

### Using the prebuilt installation package

Download the XAP file and install it on your device by using the Application Deployment tool that comes with the Windows Phone 8 SDK.

### Building the application

Download the application solution source code and open the `DrumkitX.sln` file in the Microsoft Visual Studio Express for Windows Phone 8. Start building and running the application by hitting F5 or selecting Start Debugging from the Debug menu.

## Design

DrumkitX is a port from Drumkit XNA, displaying a traditional drumset for the user to play with.  You can record your beats and play them back later. It is also possible to play the drums on top of your last recording. DrumkitX has support for multipoint touch, just like Drumkit XNA.

![Screenshot](https://github.com/nokia-developer/drumkitx/raw/master/doc/dxdk-drumming-view.2.png)

## Implementation

### Architecture overview

The basic structure of DrumkitX was generated with the *[Windows Phone XAML and Direct3D App](http://msdn.microsoft.com/en-us/library/windowsphone/develop/jj207012(v=vs.105).aspx)* wizard in Visual Studio. The following diagram is a high-level overview of the architecture:

![Overview](https://github.com/nokia-developer/drumkitx/raw/master/doc/DrumkitX_Overview.png)

`DrumkitX` is the managed component part of the solution. It is structured like a regular XAML app with pages and C# code-behind classes. In the XAML and Direct3D App template, the Direct3D content is rendered onto a `DrawingSurface` control that is laid out in regular XAML like any other interface element.

`DrumkitXComp` is the native C++ component that takes care of graphics and audio using Direct3D and XAudio2. It knows nothing of the managed component, it is only provided with a surface to draw onto.

The native component uses the [http://directxtk.codeplex.com/ DirectX Toolkit] to simplify resource handling and drawing, specifically loading textures with `DDSTextureLoader` and drawing them with `SpriteBatch`.

### Detailed Structure

The following diagram represents a more detailed view:

![Detailed architecture view](https://github.com/nokia-developer/drumkitx/raw/master/doc/DrumkitX_Detail_View.png)

The main page has a `DrawingSurface` control, and sets a `Direct3DInterop` instance to be its content provider, wrapped in a `Direct3DContentProvider` instance. `Direct3DInterop` acts as a bridge between the managed and native worlds, relaying user input and device events as needed to the native parts. It has methods for starting and stopping the audio engine that get called when the app is activated or deactivated, and handlers for UI controls related to recording and playback of drum taps.

`DrumkitRenderer` is responsible for initializing graphics hardware and assets, and the actual drawing. `Direct3DInterop` calls `Update` on the renderer so that animations can be updated accordingly, and then `Render` to actually draw on the drawing surface. It receives touch events via the `Tap` method so that it can react to taps on the drum pads.

`Recorder` stores tap coordinates along with their timestamps when recording is active, and plays them back by directly calling `Tap` on the renderer. Playback using the same API makes for a simple design, and even very long recordings do not take up much memory.

When the renderer loads the drum pad graphics, it stores them as `Playable2D` instances. That class is a simple container that keeps textures, coordinates and associated sample information all in one place, but does not contain much code beyond that.

Finally, `XAudio2SoundPlayer` and associated classes are reused verbatim from the [XAudio2 audio file playback sample](http://code.msdn.microsoft.com/windowsapps/Basic-Audio-Sample-9a5bb0b7), so that file access and RIFF header parsing does not have to be reimplemented. The player stores the audio files and allows playing them back by passing a sample index, which is in turn stored by the `Playable2D` instance for any given drum pad.

### Code extracts

Following code samples from the implementation further highlight the fundamental concepts of this example application.

#### Handling touch events

Following code blocks show how the touch event handling is set up and how the touch events eventually reach the `DrumkitRenderer` which in turn plays the actual sound and shakes the drum.

`MainPage.xaml`:

```xml
...

<phone:PhoneApplicationPage
    SupportedOrientations="Landscape" Orientation="Landscape">

    <!--LayoutRoot is the root grid where all page content is placed-->
    <Grid x:Name="LayoutRoot" Background="Transparent">
        <DrawingSurface x:Name="DrawingSurface" Loaded="DrawingSurface_Loaded" />
        ...
    </Grid>

</phone:PhoneApplicationPage>
```xml

`MainPage.cs`:

```c#
...

namespace DrumkitX
{
    ...

    public partial class MainPage : PhoneApplicationPage
    {
        // Bridge to the DirectX side of the implementation
        private Direct3DInterop m_d3dInterop = new Direct3DInterop();

        ...

        private void DrawingSurface_Loaded(object sender, RoutedEventArgs e)
        {
            ...

            DrawingSurface.SetManipulationHandler(m_d3dInterop);
        }

        ...
    }
}
```

`Direct3DInterop.h`:

```cpp
...

namespace DrumkitXComp
{
    ...

    public ref class Direct3DInterop sealed : public Windows::Phone::Input::Interop::IDrawingSurfaceManipulationHandler

    ...

    private:
	DrumkitRenderer^ m_renderer;
	Recorder^ m_recorder;
        ...
    };
}
```

`Direct3DInterop.cpp`:

```cpp
...

void Direct3DInterop::SetManipulationHost(DrawingSurfaceManipulationHost^ manipulationHost)
{
    manipulationHost->PointerPressed +=
        ref new TypedEventHandler<DrawingSurfaceManipulationHost^, PointerEventArgs^>(this, &Direct3DInterop::OnPointerPressed);
}

...

void Direct3DInterop::OnPointerPressed(DrawingSurfaceManipulationHost^ sender, PointerEventArgs^ args)
{
    float x = args->CurrentPoint->Position.X * (m_renderResolution.Width / WindowBounds.Width);
    float y = args->CurrentPoint->Position.Y * (m_renderResolution.Height / WindowBounds.Height);
    m_renderer->Tap(x, y);
    m_recorder->Tap(x, y, m_timer->Total);
}
```

`DrumkitRenderer.cpp`:

```cpp
void DrumkitRenderer::Tap(float x, float y)
{
    // check pads
    POINT pt = { (long)x, (long)y };
    std::vector<std::unique_ptr<Playable2D> >::reverse_iterator iter = m_2dpads.rbegin();

    while (iter != m_2dpads.rend())
    {
        FRECT pos = (*iter)->Position();
        RECT abs = {
            (long)(pos.left * m_renderTargetSize.Width),
            (long)(pos.top * m_renderTargetSize.Height),
            (long)(pos.right * m_renderTargetSize.Width),
            (long)(pos.bottom * m_renderTargetSize.Height)
        };

        if (pt.x > abs.left && pt.x < abs.right && pt.y > abs.top && pt.y < abs.bottom) {
            (*iter)->Play(m_timeTotal);
            m_player.PlaySound((*iter)->SampleIndex());
            break;
        }
        ++iter;
    }
}
```

#### Recording

As shown above, tapping on the drums creates a touch event which is passed down to the `Direct3DInterop::OnPointerPressed` method, forwarding the event again to the `DrumkitRenderer` and to the `Recorder`. `Recorder` stores tap coordinates along with their timestamps when recording is active.

`Recorder.h`:

```cpp
...

namespace DrumkitXComp
{
    public ref class Recorder sealed
    {
    public:
        ...

        void Tap(float x, float y, float time);

        ...

    private:
        struct TapEvent {
            TapEvent(float time, float x, float y) : Time(time), X(x), Y(y) {}
                float Time;
                float X;
                float Y;
        };

        std::vector<TapEvent> m_events;

        bool m_recording;
        bool m_playing;
        float m_recordingStartTime;
        float m_playbackPosition;
        ITappable^ m_tappable;
        std::vector<TapEvent>::iterator m_nextEvent;
        ...
    };
}
```

`Recorder.cpp`:

```cpp
void Recorder::Tap(float x, float y, float time)
{
	if (m_recording)
	{
		m_events.push_back(TapEvent(time - m_recordingStartTime, x, y));
	}
}
```

#### Playback

After playback has been started, the application begins to go through the list of recorded drum taps. Playback is stopped after all the taps have been played, or after user stops the playback from user interface.

`Direct3DInterop.cpp`:

```cpp
HRESULT Direct3DInterop::GetTexture(_In_ const DrawingSurfaceSizeF* size, 
                                    _Out_ IDrawingSurfaceSynchronizedTextureNative** synchronizedTexture, 
                                    _Out_ DrawingSurfaceRectF* textureSubRectangle)
{
    ...

    // is recorder playing?
    if (m_recorder->IsPlaying())
    {
        m_recorder->AdvancePlayback(m_timer->Total, m_timer->Delta);
    }

    ...
}
```

`Recorder.cpp`:

```cpp
void Recorder::Play()
{
	m_nextEvent = m_events.begin();
	m_playbackPosition = 0;
	m_playing = true;
}

void Recorder::AdvancePlayback(float total, float delta)
{
    m_playbackPosition += delta;

    if (m_nextEvent != m_events.end())
    {
        if (m_playbackPosition >= m_nextEvent->Time)
        {
            float x = m_nextEvent->X;
            float y = m_nextEvent->Y;
            m_nextEvent++;
            m_tappable->Tap(x, y);
        }
    }
    else
    {
        m_playing = false;
    }
}
```

## Further reading

You can read more about Direct3D for Windows Phone 8 from
http://msdn.microsoft.com/en-us/library/windowsphone/develop/jj207062(v=vs.105).aspx

Another Nokia Developer example on creating DirectX application on Windows Phone is available at
http://www.developer.nokia.com/Community/Wiki/DirectX_on_Windows_Phone:_2D_Game_Example_using_DirectX_Toolkit

More information on XAudio2 can be found from http://msdn.microsoft.com/en-us/library/windows/apps/Hh405049
and from an example application http://code.msdn.microsoft.com/windowsapps/Basic-Audio-Sample-9a5bb0b7 demonstrating the use of XAudio2 in an app.

## Licensing

The example application and its source code is licensed under a permissive proprietary license. See [License.txt](https://github.com/nokia-developer/drumkitx/blob/master/License.txt).

Due to partly relying on the XAudio2 audio file playback sample mentioned above, the application is also subject to the terms of MS-LPL license. See [MS-LPL.txt](https://github.com/nokia-developer/drumkitx/blob/master/MS-LPL.txt).
