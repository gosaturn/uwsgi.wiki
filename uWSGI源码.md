>学习uWSGI源码

- 进程工作模式
- queue
- harakiri


## 接口
- uwsgi_init_queue
- uwsgi_socket_setup_protocol
- pthread_mutex_init
- uwsgi_respawn_worker
- uwsgi_backtrace


### uwsgi_start
- uwsgi_wait_for_socket
- uwsgi_setup_locking
- uwsgi_rpc_init
- uwsgi_sharedareas_init
- uwsgi_init_queue
- uwsgi_cache_create_all
- uwsgi_protocols_register
- plugin initialization
- uwsgi_bind_sockets
- uwsgi_setup_workers
- create_signal_pipe
- uwsgi_notify_ready
- uwsgi_respawn_worker
