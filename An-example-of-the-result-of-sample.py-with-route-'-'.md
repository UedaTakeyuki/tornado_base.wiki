# request
      HTTPServerRequest(protocol='http', host='raspberrypi.local:8888', method='GET', uri='/', version='HTTP/1.1', remote_ip='192.168.1.6')
    
## vars(request)
      {'_finish_time': None,
      '_start_time': 1554941545.331814,
      'arguments': {},
      'body': '',
      'body_arguments': {},
      'connection': <tornado.http1connection.HTTP1Connection object at 0x76407910>,
      'files': {},
      'headers': <tornado.httputil.HTTPHeaders object at 0x76407c10>,
      'host': 'raspberrypi.local:8888',
      'host_name': 'raspberrypi.local',
      'method': 'GET',
      'path': '/',
      'protocol': 'http',
      'query': '',
      'query_arguments': {},
      'remote_ip': '192.168.1.6',
      'server_connection': <tornado.http1connection.HTTP1ServerConnection object at 0x76407890>,
      'uri': '/',
      'version': 'HTTP/1.1'}
    
# request.connection
    <tornado.http1connection.HTTP1Connection object at 0x76407910>
    
## vars(request.connection)
    {'_body_timeout': None,
    '_chunking_output': None,
    '_close_callback': <function null_wrapper at 0x76c27d30>,
    '_disconnect_on_finish': False,
    '_expected_content_remaining': None,
    '_finish_future': <tornado.concurrent.Future object at 0x76407930>,
    '_max_body_size': 104857600,
    '_pending_write': None,
    '_read_finished': True,
    '_request_headers': <tornado.httputil.HTTPHeaders object at 0x76407c10>,
    '_request_start_line': RequestStartLine(method='GET', path='/', version='HTTP/1.1'),
    '_response_start_line': None,
    '_write_callback': None,
    '_write_finished': False,
    '_write_future': None,
    'context': <tornado.httpserver._HTTPRequestContext object at 0x76407870>,
    'is_client': False,
    'no_keep_alive': False,
    'params': <tornado.http1connection.HTTP1ConnectionParameters object at 0x76407510>,
    'stream': <tornado.iostream.IOStream object at 0x76407830>}
    
### vars(request.connection._close_callback)
      {'_wrapped': True}
    
### vars(request.connection._finish_future)
      {'_callbacks': [],
      '_done': False,
      '_exc_info': None,
      '_log_traceback': False,
      '_result': None,
      '_tb_logger': None}
    
### vars(request.connection.context)
      {'_orig_protocol': 'http',
      '_orig_remote_ip': '192.168.1.6',
      'address': ('192.168.1.6', 54868),
      'address_family': 2,
      'protocol': 'http',
      'remote_ip': '192.168.1.6',
      'trusted_downstream': set([])}
    
### vars(request.connection.params)
      {'body_timeout': None,
      'chunk_size': 65536,
      'decompress': False,
      'header_timeout': 3600,
      'max_body_size': None,
      'max_header_size': 65536,
      'no_keep_alive': False}
    
### vars(request.connection.stream)
      {'_after_user_read_buffer': None,
      '_close_callback': None,
      '_closed': False,
      '_connect_callback': None,
      '_connect_future': None,
      '_connecting': False,
      '_pending_callbacks': 0,
      '_read_buffer': bytearray(b''),
      '_read_buffer_pos': 0,
      '_read_buffer_size': 0,
      '_read_bytes': None,
      '_read_callback': None,
      '_read_delimiter': None,
      '_read_future': None,
      '_read_max_bytes': 65536,
      '_read_partial': False,
      '_read_regex': None,
      '_read_until_close': False,
      '_ssl_connect_future': None,
      '_state': 25,
      '_streaming_callback': None,
      '_total_write_done_index': 0,
      '_total_write_index': 0,
      '_user_read_buffer': False,
      '_write_buffer': <tornado.iostream._StreamBuffer object at 0x76407850>,
      '_write_callback': None,
      '_write_futures': deque([]),
      'error': None,
      'io_loop': <tornado.platform.epoll.EPollIOLoop object at 0x764075f0>,
      'max_buffer_size': 104857600,
      'max_write_buffer_size': None,
      'read_chunk_size': 65536,
      'socket': <socket._socketobject object at 0x76444d88>}
    
# request.headers
      <tornado.httputil.HTTPHeaders object at 0x76407c10>
    
## vars(request.headers)
      {'_as_list': {'Accept' ['text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3'],
              'Accept-Encoding': ['gzip, deflate'],
              'Accept-Language': ['ja,fr;q=0.9,en;q=0.8,en-US;q=0.7'],
              'Cache-Control': ['max-age=0'],
              'Connection': ['keep-alive'],
              'Host': ['raspberrypi.local:8888'],
              'If-None-Match': ['"2ac176e55dad54a591455c53c2b3fecf5b601c2b"'],
              'Upgrade-Insecure-Requests': ['1'],
              'User-Agent': ['Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/73.0.3683.86 Safari/537.36']},
     '_dict': {'Accept':     'text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3',
           'Accept-Encoding': 'gzip, deflate',
           'Accept-Language': 'ja,fr;q=0.9,en;q=0.8,en-US;q=0.7',
           'Cache-Control': 'max-age=0',
           'Connection': 'keep-alive',
           'Host': 'raspberrypi.local:8888',
           'If-None-Match': '"2ac176e55dad54a591455c53c2b3fecf5b601c2b"',
           'Upgrade-Insecure-Requests': '1',
           'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/73.0.3683.86 Safari/537.36'},
      '_last_key': 'If-None-Match'}

## request.headers.keys and values
- Accept-Language = ja,fr;q=0.9,en;q=0.8,en-US;q=0.7
- Accept-Encoding = gzip, deflate
- Connection = keep-alive
- Accept = text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3
- User-Agent = Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/73.0.3683.86 Safari/537.36
- Host = raspberrypi.local:8888
- Cache-Control = max-age=0
- If-None-Match = "2ac176e55dad54a591455c53c2b3fecf5b601c2b"
- Upgrade-Insecure-Requests = 1

# request.server_connection
      <tornado.http1connection.HTTP1ServerConnection object at 0x76407890>

    
## vars(request.server_connection)

    
      {'_serving_future': <tornado.concurrent.Future object at 0x764078f0>,
      'context': <tornado.httpserver._HTTPRequestContext object at 0x76407870>,
      'params': <tornado.http1connection.HTTP1ConnectionParameters object at 0x76407510>,
      'stream': <tornado.iostream.IOStream object at 0x76407830>}