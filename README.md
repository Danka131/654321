using System;
using System.Collections.Generic;
using System.Linq;
using System.IO;
using Newtonsoft.Json;

namespace Shop
{
    public class OrderService
    {
        public List<Order> Orders;
        private string path = "orders.json";
        
        public OrderService()
        {
            Orders = new List<Order>();
            if (File.Exists(path))
            {
                var json = File.ReadAllText(path);
                Orders = JsonConvert.DeserializeObject<List<Order>>(json);
            }
        }
        
        public int CreateOrder(string customerName, List<string> items)
        {
            var order = new Order();
            order.Customer = customerName;
            order.Items = items;
            order.Status = "New";
            order.CreatedAt = DateTime.Now;
            order.Id = Orders.Count + 1;
            
            Orders.Add(order);
            SaveToFile();
            return order.Id;
        }
        
        public void UpdateStatus(int orderId, string status)
        {
            var order = GetOrder(orderId);
            if (order != null)
            {
                order.Status = status;
                SaveToFile();
            }
        }
        
        public Order GetOrder(int orderId)
        {
            foreach (var o in Orders)
            {
                if (o.Id == orderId)
                    return o;
            }
            return null;
        }
        
        public List<Order> GetCustomerOrders(string customer)
        {
            var result = new List<Order>();
            for (int i = 0; i < Orders.Count; i++)
            {
                if (Orders[i].Customer == customer)
                    result.Add(Orders[i]);
            }
            return result;
        }
        
        public decimal CalculateTotal(int orderId)
        {
            var order = GetOrder(orderId);
            decimal total = 0;
            
            foreach (var item in order.Items)
            {
                if (item == "Laptop") total += 1000;
                else if (item == "Mouse") total += 25;
                else if (item == "Keyboard") total += 60;
                else if (item == "Monitor") total += 300;
            }
            
            return total;
        }
        
        private void SaveToFile()
        {
            var json = JsonConvert.SerializeObject(Orders);
            File.WriteAllText(path, json);
        }
    }
    
    public class Order
    {
        public int Id;
        public string Customer;
        public List<string> Items;
        public string Status;
        public DateTime CreatedAt;
        public DateTime? ShippedAt;
        public DateTime? DeliveredAt;
    }
    
    public class Program
    {
        static void Main()
        {
            var service = new OrderService();
            var orderId = service.CreateOrder("John Doe", new List<string> { "Laptop", "Mouse" });
            Console.WriteLine($"Order created: {orderId}");
            
            service.UpdateStatus(orderId, "Processing");
            var total = service.CalculateTotal(orderId);
            Console.WriteLine($"Total: ${total}");
            
            var orders = service.GetCustomerOrders("John Doe");
            Console.WriteLine($"Found {orders.Count} orders");
        }
    }
}
