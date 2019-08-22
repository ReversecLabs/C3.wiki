This is the minimal code ("empty Channel") template, where $ChannelClassName$ should be replaced with actual Channel name (e.g. Slack).
```C++
#include "StdAfx.h"

namespace MWR::C3::Interfaces::Channels
{
    struct $ChannelClassName$ : Channel<$ChannelClassName$>
    {
        $ChannelClassName$(ByteView arguments)
        {

        }

        void OnSendToChannel(ByteView packet) override
        {

        }

        ByteVector OnReceiveFromChannel() override
        {
            return {};
        }

        static ByteView GetCapability()
        {
            return R"_(
				{
					"create":
					{
						"arguments":
						[
							{
								"type": "binary",
								"name": "arguments",
							},
						]
					},
					"commands":
					[
					]
				})_";
        }
    };
}
```

If the static `GetCapability` method is missing (just like above) then C3 will implicitly generate one with following contents:

```C++
ByteView $ChannelClassName$::GetCapability()
{
	return R"_(
		{
			"create":
			{
				"arguments":
				[
					{
						"type": "binary",
						"name": "arguments",
					},
				]
			},
			"commands":
			[
			]
		})_";
}
```
