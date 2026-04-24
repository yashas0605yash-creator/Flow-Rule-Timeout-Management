# Flow-Rule-Timeout-Management
from ryu.base import app_manager 
from ryu.controller import ofp_event 
from ryu.controller.handler import CONFIG_DISPATCHER, MAIN_DISPATCHER 
from ryu.controller.handler import set_ev_cls 
from ryu.ofproto import ofproto_v1_3 
from ryu.lib.packet import packet 
from ryu.lib.packet import ethernet 
class TimeoutManager(app_manager.RyuApp): 
OFP_VERSIONS = [ofproto_v1_3.OFP_VERSION] 
def __init__(self, *args, **kwargs): 
super(TimeoutManager, self).__init__(*args, **kwargs) 
self.mac_to_port = {} 
# Switch Features Handler 
@set_ev_cls(ofp_event.EventOFPSwitchFeatures, CONFIG_DISPATCHER) 
def switch_features_handler(self, ev): 
datapath = ev.msg.datapath 
ofproto = datapath.ofproto 
parser = datapath.ofproto_parser 
# Table-miss flow entry 
match = parser.OFPMatch() 
actions = [ 
parser.OFPActionOutput( 
ofproto.OFPP_CONTROLLER, 
ofproto.OFPCML_NO_BUFFER 
) 
] 
self.add_flow(datapath, 0, match, actions) 
# Function to Add Flow Rules 
def add_flow(self, datapath, priority, match, actions, 
idle_timeout=10, hard_timeout=30): 
ofproto = datapath.ofproto 
parser = datapath.ofproto_parser 
 
        instructions = [ 
            parser.OFPInstructionActions( 
                ofproto.OFPIT_APPLY_ACTIONS, 
                actions 
            ) 
        ] 
 
        mod = parser.OFPFlowMod( 
            datapath=datapath, 
            priority=priority, 
            match=match, 
            instructions=instructions, 
            idle_timeout=idle_timeout, 
            hard_timeout=hard_timeout 
        ) 
 
        datapath.send_msg(mod) 
 
    # Packet In Handler 
    @set_ev_cls(ofp_event.EventOFPPacketIn, MAIN_DISPATCHER) 
    def packet_in_handler(self, ev): 
 
        msg = ev.msg 
        datapath = msg.datapath 
        ofproto = datapath.ofproto 
        parser = datapath.ofproto_parser 
 
        dpid = datapath.id 
        self.mac_to_port.setdefault(dpid, {}) 
 
        pkt = packet.Packet(msg.data) 
        eth = pkt.get_protocol(ethernet.ethernet) 
 
        dst = eth.dst 
        src = eth.src 
 
        in_port = msg.match['in_port'] 
 
        # Learn MAC address 
        self.mac_to_port[dpid][src] = in_port 
 
        # Decide output port 
        if dst in self.mac_to_port[dpid]: 
            out_port = self.mac_to_port[dpid][dst] 
        else: 
            out_port = ofproto.OFPP_FLOOD 
 
        actions = [parser.OFPActionOutput(out_port)] 
 
        # Install flow if destination known 
        if out_port != ofproto.OFPP_FLOOD: 
            match = parser.OFPMatch( 
                in_port=in_port, 
                eth_src=src, 
                eth_dst=dst 
            ) 
 
            self.add_flow( 
                datapath, 
                1, 
                match, 
                actions, 
                idle_timeout=10, 
                hard_timeout=30 
            ) 
 
        # Send packet out 
        out = parser.OFPPacketOut( 
            datapath=datapath, 
            buffer_id=msg.buffer_id, 
            in_port=in_port, 
            actions=actions, 
            data=msg.data 
        ) 
 
        datapath.send_msg(out)
