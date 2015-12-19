package me.ahmadksa10.kits;

import org.bukkit.Bukkit;
import org.bukkit.ChatColor;
import org.bukkit.Material;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.bukkit.plugin.java.JavaPlugin;

public class KITS extends JavaPlugin {
	
	public void onEnable(){
		
		Bukkit.getServer().getConsoleSender().sendMessage("Plugin Was Enabled!.");
		
	}
	
	public boolean onCommand(CommandSender sender,Command cmd, String CommandLabel, String[] args){
		Player p = (Player) sender;
		if(cmd.getName().equalsIgnoreCase("kit")){
			if(p.hasPermission("kit.member1")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.ARROW, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.member2")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.member3")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.member4")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.vip1")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.vip2")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.vip3")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.vip4")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.yt1")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.yt2")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.yt3")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.yt4")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
			}else if(p.hasPermission("kit.member1") && p.hasPermission("kit.member2") && p.hasPermission("kit.member3") && p.hasPermission("kit.member4") && 
					p.hasPermission("kit.vip1") && p.hasPermission("kit.vip2")){
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.GOLDEN_APPLE, 3));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().addItem(new ItemStack(Material.DIAMOND_SWORD));
				p.getInventory().setBoots(new ItemStack(Material.DIAMOND_BOOTS));
				p.getInventory().setLeggings(new ItemStack(Material.DIAMOND_LEGGINGS));
				p.getInventory().setChestplate(new ItemStack(Material.DIAMOND_CHESTPLATE));
				p.getInventory().setHelmet(new ItemStack(Material.DIAMOND_HELMET));
				
			}else{
				p.sendMessage(ChatColor.RED + "Error:" + ChatColor.DARK_RED + "You Don't have Rank In The Server.");
				p.sendMessage(ChatColor.DARK_RED + "Please Contact with Adminstration about the Error");
			}
			
			
		}
		return true;
	}

}
