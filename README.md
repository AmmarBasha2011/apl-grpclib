# مكتبة grpclib للغة APL

مكتبة grpclib للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `grpclib`.

## التثبيت

```
عمار مكتبة تحميل grpclib
```

أو من داخل مشروعك:

```apl
استورد grpclib
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `grpclib`، فلازم تكون متسطبة:

```
pip install grpclib
```

## الكلمات اللي بتضيفها

**262 عنصراً عربياً** (الدوال: 246، الثوابت: 16).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جربكليب_إعداد_كونفيجوراتيون` | `grpclib.config.Configuration` | دالة |
| `جربكليب_بروتوكول_H_2_بروتوكول` | `grpclib.protocol.H2Protocol` | دالة |
| `جربكليب_بروتوكول_H_2_بروتوكول_باوس_وريتينج` | `grpclib.protocol.H2Protocol.pause_writing` | دالة |
| `جربكليب_بروتوكول_H_2_بروتوكول_بيانات_ريسيفيد` | `grpclib.protocol.H2Protocol.data_received` | دالة |
| `جربكليب_بروتوكول_H_2_بروتوكول_ريسوم_وريتينج` | `grpclib.protocol.H2Protocol.resume_writing` | دالة |
| `جربكليب_بروتوكول_H_2_بروتوكول_كونيكتيون_لوست` | `grpclib.protocol.H2Protocol.connection_lost` | دالة |
| `جربكليب_بروتوكول_H_2_بروتوكول_كونيكتيون_ماد` | `grpclib.protocol.H2Protocol.connection_made` | دالة |
| `جربكليب_بروتوكول_اكيد_بيانات` | `grpclib.protocol.AckedData` | دالة |
| `جربكليب_بروتوكول_بوفير` | `grpclib.protocol.Buffer` | دالة |
| `جربكليب_بروتوكول_بوفير_أضف` | `grpclib.protocol.Buffer.add` | دالة |
| `جربكليب_بروتوكول_بوفير_اقرأ` | `grpclib.protocol.Buffer.read` | دالة |
| `جربكليب_بروتوكول_بوفير_وناكيد_حجم` | `grpclib.protocol.Buffer.unacked_size` | دالة |
| `جربكليب_بروتوكول_بوفير_يوف` | `grpclib.protocol.Buffer.eof` | دالة |
| `جربكليب_بروتوكول_بير` | `grpclib.protocol.Peer` | دالة |
| `جربكليب_بروتوكول_بير_ادر` | `grpclib.protocol.Peer.addr` | دالة |
| `جربكليب_بروتوكول_بير_سيرت` | `grpclib.protocol.Peer.cert` | دالة |
| `جربكليب_بروتوكول_تدفق` | `grpclib.protocol.Stream` | دالة |
| `جربكليب_بروتوكول_تدفق_ريسيت` | `grpclib.protocol.Stream.reset` | دالة |
| `جربكليب_بروتوكول_تدفق_ريسيت_نويت` | `grpclib.protocol.Stream.reset_nowait` | دالة |
| `جربكليب_بروتوكول_تدفق_ريكف_بيانات` | `grpclib.protocol.Stream.recv_data` | دالة |
| `جربكليب_بروتوكول_تدفق_ريكف_تريليرس` | `grpclib.protocol.Stream.recv_trailers` | دالة |
| `جربكليب_بروتوكول_تدفق_ريكف_هيديرس` | `grpclib.protocol.Stream.recv_headers` | دالة |
| `جربكليب_بروتوكول_تدفق_سيند_بيانات` | `grpclib.protocol.Stream.send_data` | دالة |
| `جربكليب_بروتوكول_تدفق_سيند_ريكويست` | `grpclib.protocol.Stream.send_request` | دالة |
| `جربكليب_بروتوكول_تدفق_سيند_هيديرس` | `grpclib.protocol.Stream.send_headers` | دالة |
| `جربكليب_بروتوكول_تدفق_نهاية` | `grpclib.protocol.Stream.end` | دالة |
| `جربكليب_بروتوكول_تدفق_ينيت_تدفق` | `grpclib.protocol.Stream.init_stream` | دالة |
| `جربكليب_بروتوكول_كونيكتيون` | `grpclib.protocol.Connection` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_أغلق` | `grpclib.protocol.Connection.close` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_إنشاء_تدفق` | `grpclib.protocol.Connection.create_stream` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_اك` | `grpclib.protocol.Connection.ack` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_باوس_وريتينج` | `grpclib.protocol.Connection.pause_writing` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_بيانات_سيند_بروسيس` | `grpclib.protocol.Connection.data_send_process` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_بينج_اك_بروسيس` | `grpclib.protocol.Connection.ping_ack_process` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_جلب_بير` | `grpclib.protocol.Connection.get_peer` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_ريسوم_وريتينج` | `grpclib.protocol.Connection.resume_writing` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_فلوش` | `grpclib.protocol.Connection.flush` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_فيد` | `grpclib.protocol.Connection.feed` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_هل_كلوسينج` | `grpclib.protocol.Connection.is_closing` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_هيديرس_سيند_بروسيس` | `grpclib.protocol.Connection.headers_send_process` | دالة |
| `جربكليب_بروتوكول_كونيكتيون_ينيتياليز` | `grpclib.protocol.Connection.initialize` | دالة |
| `جربكليب_بروتوكول_مجرد_هاندلير` | `grpclib.protocol.AbstractHandler` | دالة |
| `جربكليب_بروتوكول_مجرد_هاندلير_أغلق` | `grpclib.protocol.AbstractHandler.close` | دالة |
| `جربكليب_بروتوكول_مجرد_هاندلير_اكسيبت` | `grpclib.protocol.AbstractHandler.accept` | دالة |
| `جربكليب_بروتوكول_مجرد_هاندلير_كانسيل` | `grpclib.protocol.AbstractHandler.cancel` | دالة |
| `جربكليب_بروتوكول_وناكيد_بيانات` | `grpclib.protocol.UnackedData` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور` | `grpclib.protocol.EventsProcessor` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_أغلق` | `grpclib.protocol.EventsProcessor.close` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس` | `grpclib.protocol.EventsProcessor.process` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_بريوريتي_وبداتيد` | `grpclib.protocol.EventsProcessor.process_priority_updated` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_بيانات_ريسيفيد` | `grpclib.protocol.EventsProcessor.process_data_received` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_بينج_اك_ريسيفيد` | `grpclib.protocol.EventsProcessor.process_ping_ack_received` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_بينج_ريسيفيد` | `grpclib.protocol.EventsProcessor.process_ping_received` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_تدفق_ريسيت` | `grpclib.protocol.EventsProcessor.process_stream_reset` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_تدفق_ينديد` | `grpclib.protocol.EventsProcessor.process_stream_ended` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_تريليرس_ريسيفيد` | `grpclib.protocol.EventsProcessor.process_trailers_received` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_ريسبونس_ريسيفيد` | `grpclib.protocol.EventsProcessor.process_response_received` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_ريكويست_ريسيفيد` | `grpclib.protocol.EventsProcessor.process_request_received` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_ريموت_سيتينجس_تشانجيد` | `grpclib.protocol.EventsProcessor.process_remote_settings_changed` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_سيتينجس_اكنوليدجيد` | `grpclib.protocol.EventsProcessor.process_settings_acknowledged` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_كونيكتيون_تيرميناتيد` | `grpclib.protocol.EventsProcessor.process_connection_terminated` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_بروسيس_نافذة_وبداتيد` | `grpclib.protocol.EventsProcessor.process_window_updated` | دالة |
| `جربكليب_بروتوكول_يفينتس_بروسيسور_ريجيستير` | `grpclib.protocol.EventsProcessor.register` | دالة |
| `جربكليب_بلوجين_مين_بوفير` | `grpclib.plugin.main.Buffer` | دالة |
| `جربكليب_بلوجين_مين_بوفير_أضف` | `grpclib.plugin.main.Buffer.add` | دالة |
| `جربكليب_بلوجين_مين_بوفير_كونتينت` | `grpclib.plugin.main.Buffer.content` | دالة |
| `جربكليب_بلوجين_مين_بوفير_يندينت` | `grpclib.plugin.main.Buffer.indent` | دالة |
| `جربكليب_بلوجين_مين_ريندير` | `grpclib.plugin.main.render` | دالة |
| `جربكليب_بلوجين_مين_سيرفيك` | `grpclib.plugin.main.Service` | دالة |
| `جربكليب_بلوجين_مين_ميثود` | `grpclib.plugin.main.Method` | دالة |
| `جربكليب_بلوجين_مين_مين` | `grpclib.plugin.main.main` | دالة |
| `جربكليب_تدفق_تدفق_مكرر` | `grpclib.stream.StreamIterator` | دالة |
| `جربكليب_تدفق_تدفق_مكرر_ريكف_ميساج` | `grpclib.stream.StreamIterator.recv_message` | دالة |
| `جربكليب_تدفق_ريكف_ميساج` | `grpclib.stream.recv_message` | دالة |
| `جربكليب_تدفق_سيند_ميساج` | `grpclib.stream.send_message` | دالة |
| `جربكليب_تشانيلز_سيرفيك_تشانيلز` | `grpclib.channelz.service.Channelz` | دالة |
| `جربكليب_تشانيلز_سيرفيك_تشانيلز_جلب_تشانيل` | `grpclib.channelz.service.Channelz.GetChannel` | دالة |
| `جربكليب_تشانيلز_سيرفيك_تشانيلز_جلب_توب_تشانيلس` | `grpclib.channelz.service.Channelz.GetTopChannels` | دالة |
| `جربكليب_تشانيلز_سيرفيك_تشانيلز_جلب_سوبتشانيل` | `grpclib.channelz.service.Channelz.GetSubchannel` | دالة |
| `جربكليب_تشانيلز_سيرفيك_تشانيلز_جلب_سوكيت` | `grpclib.channelz.service.Channelz.GetSocket` | دالة |
| `جربكليب_تشانيلز_سيرفيك_تشانيلز_جلب_سيرفير` | `grpclib.channelz.service.Channelz.GetServer` | دالة |
| `جربكليب_تشانيلز_سيرفيك_تشانيلز_جلب_سيرفير_سوكيتس` | `grpclib.channelz.service.Channelz.GetServerSockets` | دالة |
| `جربكليب_تشانيلز_سيرفيك_تشانيلز_جلب_سيرفيرس` | `grpclib.channelz.service.Channelz.GetServers` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_ادريس` | `grpclib.channelz.v1.channelz_pb2.Address` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_تشانيل` | `grpclib.channelz.v1.channelz_pb2.Channel` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_تشانيل_بيانات` | `grpclib.channelz.v1.channelz_pb2.ChannelData` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_تشانيل_تراك` | `grpclib.channelz.v1.channelz_pb2.ChannelTrace` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_تشانيل_تراك_يفينت` | `grpclib.channelz.v1.channelz_pb2.ChannelTraceEvent` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_تشانيل_ريف` | `grpclib.channelz.v1.channelz_pb2.ChannelRef` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_تشانيل_كونيكتيفيتي_حالة` | `grpclib.channelz.v1.channelz_pb2.ChannelConnectivityState` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_تشانيل_ريسبونس` | `grpclib.channelz.v1.channelz_pb2.GetChannelResponse` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_تشانيل_ريكويست` | `grpclib.channelz.v1.channelz_pb2.GetChannelRequest` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_توب_تشانيلس_ريسبونس` | `grpclib.channelz.v1.channelz_pb2.GetTopChannelsResponse` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_توب_تشانيلس_ريكويست` | `grpclib.channelz.v1.channelz_pb2.GetTopChannelsRequest` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_سوبتشانيل_ريسبونس` | `grpclib.channelz.v1.channelz_pb2.GetSubchannelResponse` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_سوبتشانيل_ريكويست` | `grpclib.channelz.v1.channelz_pb2.GetSubchannelRequest` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_سوكيت_ريسبونس` | `grpclib.channelz.v1.channelz_pb2.GetSocketResponse` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_سوكيت_ريكويست` | `grpclib.channelz.v1.channelz_pb2.GetSocketRequest` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_سيرفير_ريسبونس` | `grpclib.channelz.v1.channelz_pb2.GetServerResponse` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_سيرفير_ريكويست` | `grpclib.channelz.v1.channelz_pb2.GetServerRequest` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_سيرفير_سوكيتس_ريسبونس` | `grpclib.channelz.v1.channelz_pb2.GetServerSocketsResponse` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_سيرفير_سوكيتس_ريكويست` | `grpclib.channelz.v1.channelz_pb2.GetServerSocketsRequest` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_سيرفيرس_ريسبونس` | `grpclib.channelz.v1.channelz_pb2.GetServersResponse` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_جلب_سيرفيرس_ريكويست` | `grpclib.channelz.v1.channelz_pb2.GetServersRequest` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سوبتشانيل` | `grpclib.channelz.v1.channelz_pb2.Subchannel` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سوبتشانيل_ريف` | `grpclib.channelz.v1.channelz_pb2.SubchannelRef` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سوكيت` | `grpclib.channelz.v1.channelz_pb2.Socket` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سوكيت_بيانات` | `grpclib.channelz.v1.channelz_pb2.SocketData` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سوكيت_خيار` | `grpclib.channelz.v1.channelz_pb2.SocketOption` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سوكيت_خيار_تكب_معلومات` | `grpclib.channelz.v1.channelz_pb2.SocketOptionTcpInfo` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سوكيت_خيار_لينجير` | `grpclib.channelz.v1.channelz_pb2.SocketOptionLinger` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سوكيت_خيار_مهلة` | `grpclib.channelz.v1.channelz_pb2.SocketOptionTimeout` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سوكيت_ريف` | `grpclib.channelz.v1.channelz_pb2.SocketRef` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سيرفير` | `grpclib.channelz.v1.channelz_pb2.Server` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سيرفير_بيانات` | `grpclib.channelz.v1.channelz_pb2.ServerData` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سيرفير_ريف` | `grpclib.channelz.v1.channelz_pb2.ServerRef` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_ب_2_سيكوريتي` | `grpclib.channelz.v1.channelz_pb2.Security` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_جربك_تشانيلز_أساس` | `grpclib.channelz.v1.channelz_grpc.ChannelzBase` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_جربك_تشانيلز_أساس_جلب_تشانيل` | `grpclib.channelz.v1.channelz_grpc.ChannelzBase.GetChannel` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_جربك_تشانيلز_أساس_جلب_توب_تشانيلس` | `grpclib.channelz.v1.channelz_grpc.ChannelzBase.GetTopChannels` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_جربك_تشانيلز_أساس_جلب_سوبتشانيل` | `grpclib.channelz.v1.channelz_grpc.ChannelzBase.GetSubchannel` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_جربك_تشانيلز_أساس_جلب_سوكيت` | `grpclib.channelz.v1.channelz_grpc.ChannelzBase.GetSocket` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_جربك_تشانيلز_أساس_جلب_سيرفير` | `grpclib.channelz.v1.channelz_grpc.ChannelzBase.GetServer` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_جربك_تشانيلز_أساس_جلب_سيرفير_سوكيتس` | `grpclib.channelz.v1.channelz_grpc.ChannelzBase.GetServerSockets` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_جربك_تشانيلز_أساس_جلب_سيرفيرس` | `grpclib.channelz.v1.channelz_grpc.ChannelzBase.GetServers` | دالة |
| `جربكليب_تشانيلز_ف_1_تشانيلز_جربك_تشانيلز_ستوب` | `grpclib.channelz.v1.channelz_grpc.ChannelzStub` | دالة |
| `جربكليب_ريفليكتيون_سيرفيك_سيرفير_ريفليكتيون` | `grpclib.reflection.service.ServerReflection` | دالة |
| `جربكليب_ريفليكتيون_سيرفيك_سيرفير_ريفليكتيون_سيرفير_ريفليكتيون_معلومات` | `grpclib.reflection.service.ServerReflection.ServerReflectionInfo` | دالة |
| `جربكليب_ريفليكتيون_سيرفيك_سيرفير_ريفليكتيون_مدّد` | `grpclib.reflection.service.ServerReflection.extend` | دالة |
| `جربكليب_ريفليكتيون_ف_1_الفا_ريفليكتيون_ب_2_خطأ_ريسبونس` | `grpclib.reflection.v1alpha.reflection_pb2.ErrorResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_الفا_ريفليكتيون_ب_2_سيرفير_ريفليكتيون_ريسبونس` | `grpclib.reflection.v1alpha.reflection_pb2.ServerReflectionResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_الفا_ريفليكتيون_ب_2_سيرفير_ريفليكتيون_ريكويست` | `grpclib.reflection.v1alpha.reflection_pb2.ServerReflectionRequest` | دالة |
| `جربكليب_ريفليكتيون_ف_1_الفا_ريفليكتيون_ب_2_سيرفيك_ريسبونس` | `grpclib.reflection.v1alpha.reflection_pb2.ServiceResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_الفا_ريفليكتيون_ب_2_قائمة_سيرفيك_ريسبونس` | `grpclib.reflection.v1alpha.reflection_pb2.ListServiceResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_الفا_ريفليكتيون_ب_2_ملف_ديسكريبتور_ريسبونس` | `grpclib.reflection.v1alpha.reflection_pb2.FileDescriptorResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_الفا_ريفليكتيون_ب_2_يكستينسيون_رقم_ريسبونس` | `grpclib.reflection.v1alpha.reflection_pb2.ExtensionNumberResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_الفا_ريفليكتيون_ب_2_يكستينسيون_ريكويست` | `grpclib.reflection.v1alpha.reflection_pb2.ExtensionRequest` | دالة |
| `جربكليب_ريفليكتيون_ف_1_الفا_ريفليكتيون_جربك_سيرفير_ريفليكتيون_أساس` | `grpclib.reflection.v1alpha.reflection_grpc.ServerReflectionBase` | دالة |
| `جربكليب_ريفليكتيون_ف_1_الفا_ريفليكتيون_جربك_سيرفير_ريفليكتيون_أساس_سيرفير_ريفليكتيون_معلومات` | `grpclib.reflection.v1alpha.reflection_grpc.ServerReflectionBase.ServerReflectionInfo` | دالة |
| `جربكليب_ريفليكتيون_ف_1_الفا_ريفليكتيون_جربك_سيرفير_ريفليكتيون_ستوب` | `grpclib.reflection.v1alpha.reflection_grpc.ServerReflectionStub` | دالة |
| `جربكليب_ريفليكتيون_ف_1_ريفليكتيون_ب_2_خطأ_ريسبونس` | `grpclib.reflection.v1.reflection_pb2.ErrorResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_ريفليكتيون_ب_2_سيرفير_ريفليكتيون_ريسبونس` | `grpclib.reflection.v1.reflection_pb2.ServerReflectionResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_ريفليكتيون_ب_2_سيرفير_ريفليكتيون_ريكويست` | `grpclib.reflection.v1.reflection_pb2.ServerReflectionRequest` | دالة |
| `جربكليب_ريفليكتيون_ف_1_ريفليكتيون_ب_2_سيرفيك_ريسبونس` | `grpclib.reflection.v1.reflection_pb2.ServiceResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_ريفليكتيون_ب_2_قائمة_سيرفيك_ريسبونس` | `grpclib.reflection.v1.reflection_pb2.ListServiceResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_ريفليكتيون_ب_2_ملف_ديسكريبتور_ريسبونس` | `grpclib.reflection.v1.reflection_pb2.FileDescriptorResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_ريفليكتيون_ب_2_يكستينسيون_رقم_ريسبونس` | `grpclib.reflection.v1.reflection_pb2.ExtensionNumberResponse` | دالة |
| `جربكليب_ريفليكتيون_ف_1_ريفليكتيون_ب_2_يكستينسيون_ريكويست` | `grpclib.reflection.v1.reflection_pb2.ExtensionRequest` | دالة |
| `جربكليب_ريفليكتيون_ف_1_ريفليكتيون_جربك_سيرفير_ريفليكتيون_أساس` | `grpclib.reflection.v1.reflection_grpc.ServerReflectionBase` | دالة |
| `جربكليب_ريفليكتيون_ف_1_ريفليكتيون_جربك_سيرفير_ريفليكتيون_أساس_سيرفير_ريفليكتيون_معلومات` | `grpclib.reflection.v1.reflection_grpc.ServerReflectionBase.ServerReflectionInfo` | دالة |
| `جربكليب_ريفليكتيون_ف_1_ريفليكتيون_جربك_سيرفير_ريفليكتيون_ستوب` | `grpclib.reflection.v1.reflection_grpc.ServerReflectionStub` | دالة |
| `جربكليب_سيرفير_تدفق` | `grpclib.server.Stream` | دالة |
| `جربكليب_سيرفير_تدفق_ريكف_ميساج` | `grpclib.server.Stream.recv_message` | دالة |
| `جربكليب_سيرفير_تدفق_سيند_تريلينج_ميتاداتا` | `grpclib.server.Stream.send_trailing_metadata` | دالة |
| `جربكليب_سيرفير_تدفق_سيند_ميساج` | `grpclib.server.Stream.send_message` | دالة |
| `جربكليب_سيرفير_تدفق_سيند_ينيتيال_ميتاداتا` | `grpclib.server.Stream.send_initial_metadata` | دالة |
| `جربكليب_سيرفير_تدفق_كانسيل` | `grpclib.server.Stream.cancel` | دالة |
| `جربكليب_سيرفير_ريكويست_هاندلير` | `grpclib.server.request_handler` | دالة |
| `جربكليب_سيرفير_سيرفير` | `grpclib.server.Server` | دالة |
| `جربكليب_سيرفير_سيرفير_أغلق` | `grpclib.server.Server.close` | دالة |
| `جربكليب_سيرفير_سيرفير_انتظار_كلوسيد` | `grpclib.server.Server.wait_closed` | دالة |
| `جربكليب_سيرفير_سيرفير_بدء` | `grpclib.server.Server.start` | دالة |
| `جربكليب_سيرفير_هاندلير` | `grpclib.server.Handler` | دالة |
| `جربكليب_سيرفير_هاندلير_أغلق` | `grpclib.server.Handler.close` | دالة |
| `جربكليب_سيرفير_هاندلير_اكسيبت` | `grpclib.server.Handler.accept` | دالة |
| `جربكليب_سيرفير_هاندلير_انتظار_كلوسيد` | `grpclib.server.Handler.wait_closed` | دالة |
| `جربكليب_سيرفير_هاندلير_تشيك_كلوسيد` | `grpclib.server.Handler.check_closed` | دالة |
| `جربكليب_سيرفير_هاندلير_كانسيل` | `grpclib.server.Handler.cancel` | دالة |
| `جربكليب_كلينت_تدفق` | `grpclib.client.Stream` | دالة |
| `جربكليب_كلينت_تدفق_تدفق_ميثود` | `grpclib.client.StreamStreamMethod` | دالة |
| `جربكليب_كلينت_تدفق_ريكف_تريلينج_ميتاداتا` | `grpclib.client.Stream.recv_trailing_metadata` | دالة |
| `جربكليب_كلينت_تدفق_ريكف_ميساج` | `grpclib.client.Stream.recv_message` | دالة |
| `جربكليب_كلينت_تدفق_ريكف_ينيتيال_ميتاداتا` | `grpclib.client.Stream.recv_initial_metadata` | دالة |
| `جربكليب_كلينت_تدفق_سيند_ريكويست` | `grpclib.client.Stream.send_request` | دالة |
| `جربكليب_كلينت_تدفق_سيند_ميساج` | `grpclib.client.Stream.send_message` | دالة |
| `جربكليب_كلينت_تدفق_كانسيل` | `grpclib.client.Stream.cancel` | دالة |
| `جربكليب_كلينت_تدفق_نهاية` | `grpclib.client.Stream.end` | دالة |
| `جربكليب_كلينت_تدفق_وناري_ميثود` | `grpclib.client.StreamUnaryMethod` | دالة |
| `جربكليب_كلينت_تشانيل` | `grpclib.client.Channel` | دالة |
| `جربكليب_كلينت_تشانيل_أغلق` | `grpclib.client.Channel.close` | دالة |
| `جربكليب_كلينت_تشانيل_ريكويست` | `grpclib.client.Channel.request` | دالة |
| `جربكليب_كلينت_سيرفيك_ميثود` | `grpclib.client.ServiceMethod` | دالة |
| `جربكليب_كلينت_سيرفيك_ميثود_افتح` | `grpclib.client.ServiceMethod.open` | دالة |
| `جربكليب_كلينت_هاندلير` | `grpclib.client.Handler` | دالة |
| `جربكليب_كلينت_هاندلير_أغلق` | `grpclib.client.Handler.close` | دالة |
| `جربكليب_كلينت_هاندلير_اكسيبت` | `grpclib.client.Handler.accept` | دالة |
| `جربكليب_كلينت_هاندلير_كانسيل` | `grpclib.client.Handler.cancel` | دالة |
| `جربكليب_كلينت_وناري_تدفق_ميثود` | `grpclib.client.UnaryStreamMethod` | دالة |
| `جربكليب_كلينت_وناري_وناري_ميثود` | `grpclib.client.UnaryUnaryMethod` | دالة |
| `جربكليب_كونست_ستاتوس` | `grpclib.const.Status` | دالة |
| `جربكليب_كونست_كارديناليتي` | `grpclib.const.Cardinality` | دالة |
| `جربكليب_كونست_هاندلير` | `grpclib.const.Handler` | دالة |
| `جربكليب_ميتاداتا_ديكود_بين_قيمة` | `grpclib.metadata.decode_bin_value` | دالة |
| `جربكليب_ميتاداتا_ديكود_جربك_ميساج` | `grpclib.metadata.decode_grpc_message` | دالة |
| `جربكليب_ميتاداتا_ديكود_مهلة` | `grpclib.metadata.decode_timeout` | دالة |
| `جربكليب_ميتاداتا_ديكود_ميتاداتا` | `grpclib.metadata.decode_metadata` | دالة |
| `جربكليب_ميتاداتا_موعد_نهائي` | `grpclib.metadata.Deadline` | دالة |
| `جربكليب_ميتاداتا_موعد_نهائي_فروم_مهلة` | `grpclib.metadata.Deadline.from_timeout` | دالة |
| `جربكليب_ميتاداتا_موعد_نهائي_فروم_هيديرس` | `grpclib.metadata.Deadline.from_headers` | دالة |
| `جربكليب_ميتاداتا_موعد_نهائي_وقت_ريمينينج` | `grpclib.metadata.Deadline.time_remaining` | دالة |
| `جربكليب_ميتاداتا_ينكود_بين_قيمة` | `grpclib.metadata.encode_bin_value` | دالة |
| `جربكليب_ميتاداتا_ينكود_جربك_ميساج` | `grpclib.metadata.encode_grpc_message` | دالة |
| `جربكليب_ميتاداتا_ينكود_مهلة` | `grpclib.metadata.encode_timeout` | دالة |
| `جربكليب_ميتاداتا_ينكود_ميتاداتا` | `grpclib.metadata.encode_metadata` | دالة |
| `جربكليب_هيلث_تشيك_تشيك_أساس` | `grpclib.health.check.CheckBase` | دالة |
| `جربكليب_هيلث_تشيك_سيرفيك_تشيك` | `grpclib.health.check.ServiceCheck` | دالة |
| `جربكليب_هيلث_تشيك_سيرفيك_ستاتوس` | `grpclib.health.check.ServiceStatus` | دالة |
| `جربكليب_هيلث_تشيك_سيرفيك_ستاتوس_ضبط` | `grpclib.health.check.ServiceStatus.set` | دالة |
| `جربكليب_هيلث_سيرفيك_هيلث` | `grpclib.health.service.Health` | دالة |
| `جربكليب_هيلث_سيرفيك_هيلث_تشيك` | `grpclib.health.service.Health.Check` | دالة |
| `جربكليب_هيلث_سيرفيك_هيلث_واتش` | `grpclib.health.service.Health.Watch` | دالة |
| `جربكليب_هيلث_ف_1_هيلث_ب_2_هيلث_تشيك_ريسبونس` | `grpclib.health.v1.health_pb2.HealthCheckResponse` | دالة |
| `جربكليب_هيلث_ف_1_هيلث_ب_2_هيلث_تشيك_ريكويست` | `grpclib.health.v1.health_pb2.HealthCheckRequest` | دالة |
| `جربكليب_هيلث_ف_1_هيلث_جربك_هيلث_أساس` | `grpclib.health.v1.health_grpc.HealthBase` | دالة |
| `جربكليب_هيلث_ف_1_هيلث_جربك_هيلث_أساس_تشيك` | `grpclib.health.v1.health_grpc.HealthBase.Check` | دالة |
| `جربكليب_هيلث_ف_1_هيلث_جربك_هيلث_أساس_واتش` | `grpclib.health.v1.health_grpc.HealthBase.Watch` | دالة |
| `جربكليب_هيلث_ف_1_هيلث_جربك_هيلث_ستوب` | `grpclib.health.v1.health_grpc.HealthStub` | دالة |
| `جربكليب_وتيلس_جراسيفول_يكسيت` | `grpclib.utils.graceful_exit` | دالة |
| `جربكليب_وتيلس_غلاف` | `grpclib.utils.Wrapper` | دالة |
| `جربكليب_وتيلس_غلاف_كانسيل` | `grpclib.utils.Wrapper.cancel` | دالة |
| `جربكليب_وتيلس_موعد_نهائي_غلاف` | `grpclib.utils.DeadlineWrapper` | دالة |
| `جربكليب_وتيلس_موعد_نهائي_غلاف_بدء` | `grpclib.utils.DeadlineWrapper.start` | دالة |
| `جربكليب_يفينتس_ريكف_تريلينج_ميتاداتا` | `grpclib.events.RecvTrailingMetadata` | دالة |
| `جربكليب_يفينتس_ريكف_ريكويست` | `grpclib.events.RecvRequest` | دالة |
| `جربكليب_يفينتس_ريكف_ميساج` | `grpclib.events.RecvMessage` | دالة |
| `جربكليب_يفينتس_ريكف_ينيتيال_ميتاداتا` | `grpclib.events.RecvInitialMetadata` | دالة |
| `جربكليب_يفينتس_سيند_تريلينج_ميتاداتا` | `grpclib.events.SendTrailingMetadata` | دالة |
| `جربكليب_يفينتس_سيند_ريكويست` | `grpclib.events.SendRequest` | دالة |
| `جربكليب_يفينتس_سيند_ميساج` | `grpclib.events.SendMessage` | دالة |
| `جربكليب_يفينتس_سيند_ينيتيال_ميتاداتا` | `grpclib.events.SendInitialMetadata` | دالة |
| `جربكليب_يفينتس_ليستين` | `grpclib.events.listen` | دالة |
| `جربكليب_يكسيبتيونس_GRPC_خطأ` | `grpclib.exceptions.GRPCError` | دالة |
| `جربكليب_يكسيبتيونس_بروتوكول_خطأ` | `grpclib.exceptions.ProtocolError` | دالة |
| `جربكليب_يكسيبتيونس_تدفق_تيرميناتيد_خطأ` | `grpclib.exceptions.StreamTerminatedError` | دالة |
| `جربكليب_ينكودينج_أساس_ستاتوس_ديتيلس_كوديك_أساس` | `grpclib.encoding.base.StatusDetailsCodecBase` | دالة |
| `جربكليب_ينكودينج_أساس_ستاتوس_ديتيلس_كوديك_أساس_ديكود` | `grpclib.encoding.base.StatusDetailsCodecBase.decode` | دالة |
| `جربكليب_ينكودينج_أساس_ستاتوس_ديتيلس_كوديك_أساس_ينكود` | `grpclib.encoding.base.StatusDetailsCodecBase.encode` | دالة |
| `جربكليب_ينكودينج_أساس_كوديك_أساس` | `grpclib.encoding.base.CodecBase` | دالة |
| `جربكليب_ينكودينج_أساس_كوديك_أساس_ديكود` | `grpclib.encoding.base.CodecBase.decode` | دالة |
| `جربكليب_ينكودينج_أساس_كوديك_أساس_ينكود` | `grpclib.encoding.base.CodecBase.encode` | دالة |
| `جربكليب_ينكودينج_بروتو_بروتو_ستاتوس_ديتيلس_كوديك` | `grpclib.encoding.proto.ProtoStatusDetailsCodec` | دالة |
| `جربكليب_ينكودينج_بروتو_بروتو_ستاتوس_ديتيلس_كوديك_ديكود` | `grpclib.encoding.proto.ProtoStatusDetailsCodec.decode` | دالة |
| `جربكليب_ينكودينج_بروتو_بروتو_ستاتوس_ديتيلس_كوديك_ينكود` | `grpclib.encoding.proto.ProtoStatusDetailsCodec.encode` | دالة |
| `جربكليب_ينكودينج_بروتو_بروتو_كوديك` | `grpclib.encoding.proto.ProtoCodec` | دالة |
| `جربكليب_ينكودينج_بروتو_بروتو_كوديك_ديكود` | `grpclib.encoding.proto.ProtoCodec.decode` | دالة |
| `جربكليب_ينكودينج_بروتو_بروتو_كوديك_ينكود` | `grpclib.encoding.proto.ProtoCodec.encode` | دالة |
| `جربكليب_بروتوكول_TYPE_تشيكينج` | `grpclib.protocol.TYPE_CHECKING` | ثابت |
| `جربكليب_تدفق_TYPE_تشيكينج` | `grpclib.stream.TYPE_CHECKING` | ثابت |
| `جربكليب_ريفليكتيون_سيرفيك_TYPE_تشيكينج` | `grpclib.reflection.service.TYPE_CHECKING` | ثابت |
| `جربكليب_سيرفير_GRPC_كونتينت_TYPE` | `grpclib.server.GRPC_CONTENT_TYPE` | ثابت |
| `جربكليب_سيرفير_TYPE_تشيكينج` | `grpclib.server.TYPE_CHECKING` | ثابت |
| `جربكليب_كلينت_GRPC_كونتينت_TYPE` | `grpclib.client.GRPC_CONTENT_TYPE` | ثابت |
| `جربكليب_كلينت_TYPE_تشيكينج` | `grpclib.client.TYPE_CHECKING` | ثابت |
| `جربكليب_كلينت_USER_AGENT` | `grpclib.client.USER_AGENT` | ثابت |
| `جربكليب_ميتاداتا_USER_AGENT` | `grpclib.metadata.USER_AGENT` | ثابت |
| `جربكليب_هيلث_تشيك_افتراضي_CHECK_TTL` | `grpclib.health.check.DEFAULT_CHECK_TTL` | ثابت |
| `جربكليب_هيلث_تشيك_افتراضي_CHECK_مهلة` | `grpclib.health.check.DEFAULT_CHECK_TIMEOUT` | ثابت |
| `جربكليب_هيلث_سيرفيك_TYPE_تشيكينج` | `grpclib.health.service.TYPE_CHECKING` | ثابت |
| `جربكليب_وتيلس_TYPE_تشيكينج` | `grpclib.utils.TYPE_CHECKING` | ثابت |
| `جربكليب_يفينتس_TYPE_تشيكينج` | `grpclib.events.TYPE_CHECKING` | ثابت |
| `جربكليب_ينكودينج_أساس_GRPC_كونتينت_TYPE` | `grpclib.encoding.base.GRPC_CONTENT_TYPE` | ثابت |
| `جربكليب_ينكودينج_بروتو_TYPE_تشيكينج` | `grpclib.encoding.proto.TYPE_CHECKING` | ثابت |
